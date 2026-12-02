# Helm-чарт По шагам

Чарт создаёт Rollout API с фронтендом, AnalysisTemplate, Deployment worker,
Service для метрик и два Service stable/canary
и один HTTPRoute для доступа к приложению по HTTPS через существующий Envoy Gateway.
HTTP-перенаправления нет. Nginx Ingress и отдельный балансировщик не нужны.

## Внешние зависимости

- PostgreSQL: Secret из `secrets.database` с ключом `DATABASE_URL`.
- Вход: Secret из `secrets.auth` с ключами `AUTH_USERNAME`, `AUTH_PASSWORD`,
  `AUTH_SESSION_SECRET` (случайная строка от 32 символов, передаётся как `JWT_SECRET_KEY`).
  Передаётся только API. Логин и пароль используются для создания первого пользователя
  и переноса старых задач; последующие пользователи регистрируются через интерфейс,
  хеши паролей и сессии JWT хранятся в PostgreSQL.
  API выполняет Alembic `upgrade head` перед запуском; worker обновляется после API.
- Yandex Cloud: Secret из `secrets.yandex` с ключами `YANDEX_CLOUD_API_KEY`
  и `YANDEX_CLOUD_FOLDER` (только worker).
- Встроенная Kafka: `kafka.enabled`, `kafka.bootstrapServers`, `kafka.topic` и `kafka.resources`.
- `imagePullSecrets` для закрытых образов GHCR.
- Gateway `default/eg` с listener `demo-https` для
  `demo.kubepractice.ru`, допускающими маршруты из namespace `demo`.
  TLS завершается на Gateway: сертификат хранится в `default/gateway-tls`.
- KEDA для автомасштабирования worker по Kafka lag; Metrics Server сам по себе
  не предоставляет эту метрику. KEDA создаёт HPA `autoscaling/v2`.
- Argo Rollouts с Gateway API traffic-router plugin и правом изменения HTTPRoute приложения.
- Prometheus с ServiceMonitor API для автоматического анализа новой версии.
- AppProject Argo CD должен разрешать Rollout, AnalysisTemplate, AnalysisRun,
  Deployment, ReplicaSet, Pod, Service,
  HTTPRoute, `policy/PodDisruptionBudget` и `keda.sh/ScaledObject`.
  HPA создаёт оператор KEDA, а не этот chart.

Gateway и AppProject настраиваются администратором отдельно от приложения.
В локальном инфраструктурном каталоге `../kubepractice` декларации находятся
в `envoy-gateway/https.yaml` и `argocd/demo-app-project.yaml`.

## Настройки маршрута

`httpRoute.hostname` задаёт домен. `httpRoute.gateway` содержит имя, namespace
и имя HTTPS listener. Домен должен соответствовать listener и сертификату.
`httpRoute.enabled: false` отключает маршрут.

Интерфейс доступен по https://demo.kubepractice.ru/ через существующий Service.
Отдельного образа, TLS-секрета в namespace demo или домена для фронтенда нет.

## Проверка

```sh
helm lint .
helm template demo-app . -n demo
```

Адреса и теги образов обновляются workflows приложения.

## Масштабирование worker по Kafka

Все настройки находятся в основном `values.yaml`. `worker.autoscaling.enabled`
включает ScaledObject для Deployment worker; отдельный HPA вручную создавать
не нужно. Deployment не содержит `spec.replicas`, пока включено масштабирование,
чтобы Helm и Argo CD не перезаписывали число реплик, выбранное HPA.

KEDA читает **consumer lag группы `todo-generator`** в топике `kafka.topic`:
разницу между концом лога и подтвержденными offset. Это количество записей,
которые группа ещё не подтвердила, включая текущие обрабатываемые задачи;
это не число HTTP-запросов и не общее количество сохранённых сообщений Kafka.
Имя группы совпадает с текущим `worker/main.py` и намеренно зафиксировано
в ScaledObject: код worker не менялся и не читает имя группы из env.

Начальные настройки:

| Параметр | Значение |
|---|---|
| `worker.autoscaling.minReplicaCount` | 1 |
| `worker.autoscaling.maxReplicaCount` | 2 |
| `worker.autoscaling.lagThreshold` | 5 неподтверждённых сообщений на реплику |
| `worker.autoscaling.pollingInterval` | 15 секунд для опроса KEDA |
| `worker.autoscaling.scaleDownStabilizationWindowSeconds` | 300 секунд |

HPA стремится поддерживать около пяти сообщений lag на реплику: например,
при lag 10 желаемое число реплик — 2. Итог зависит от текущих метрик,
стабилизации HPA и доступности ресурсов. Интервал опроса самого HPA задаётся
контроллером Kubernetes; `pollingInterval` не меняет его.

`allowIdleConsumers: false` дополнительно ограничивает масштабирование числом
партиций. В текущем топике их две; третья реплика не ускорит обработку, пока
число партиций не увеличено. Перекос сообщений в одну партицию также ограничивает
реальный параллелизм. Параметр `offsetResetPolicy: earliest` совпадает с consumer.

Если KEDA ещё не установлена, администратор устанавливает её отдельным Helm release:

```sh
helm upgrade --install keda keda --repo https://kedacore.github.io/charts --version 2.21.1 --namespace keda --create-namespace --wait --timeout 5m
kubectl get crd scaledobjects.keda.sh
kubectl get apiservice v1beta1.external.metrics.k8s.io
```

Проверить доступ KEDA к bootstrap и адресам брокеров Kafka, разрешённым в metadata.
Текущий listener — внутренний plaintext без SASL; для защищённой Kafka потребуется
отдельный TriggerAuthentication и настройка scaler.

Перед синхронизацией через Argo CD администратор добавляет в существующий
`namespaceResourceWhitelist` проекта приложения, сохраняя остальные разрешения:

```yaml
- group: policy
  kind: PodDisruptionBudget
- group: keda.sh
  kind: ScaledObject
```

Для командного прямого `kubectl` также нужны namespaced права на ScaledObject и
PodDisruptionBudget. Chart не меняет роли пользователей или конфигурацию кластера.

Проверка после установки/синхронизации приложения:

```sh
kubectl get scaledobject,hpa,pdb -n demo
kubectl describe scaledobject demo-app-worker -n demo
kubectl describe hpa demo-app-worker -n demo
kubectl get deployment demo-app-worker -n demo -w
```

Для демонстрации создать несколько **разных задач** в приложении и запустить
генерацию шагов, чтобы lag превысил 5. Наблюдать увеличение числа worker до 2,
а после обработки очереди — постепенное уменьшение до 1. Вызовы реального LLM
расходуют квоту сервиса. При `worker.autoscaling.enabled: false` ScaledObject
не создаётся, и число worker задаётся `worker.replicaCount`.

`worker.processingDelaySeconds: 10` передаётся в контейнер как
`WORKER_PROCESSING_DELAY_SECONDS`. Новый worker задерживает обработку корректного
события на это число секунд, чтобы очередь сохранялась достаточно долго для
наблюдения HPA. Для обычной обработки установить `0`. Приложение принимает значения
от `0` до `60` секунд; отрицательные, бесконечные и нечисловые значения не допускаются.
Задержка не меняет интервалы опроса HPA и окно уменьшения числа реплик.

## PDB и завершение Pod

Для API и worker создаются отдельные PDB с `minAvailable: 1`; у них разные
селекторы. API запускается в двух репликах. При одном Ready worker PDB не
разрешит добровольно выселить последнюю реплику; при двух Ready worker
допустимо выселить одну. При плановом drain на период обслуживания может
потребоваться поднять `worker.autoscaling.minReplicaCount` до 2.

PDB применяется к Eviction API, например при `kubectl drain`. Он не блокирует
обычный `kubectl delete pod`, уменьшение Deployment через HPA или аварийную
потерю узла. Бюджет учитывает Ready Pod; наличие Ready worker само по себе
не доказывает назначение ему Kafka-партиции.

API получает `preStop` с задержкой 5 секунд для распространения изменения
endpoints, затем SIGTERM. Уже используемый Uvicorn обрабатывает SIGTERM и
ожидает завершения текущих запросов. Общий `terminationGracePeriodSeconds`
API — 60 секунд, включая preStop. `app.preStopDelaySeconds: 0` отключает задержку.
Задержка уменьшает вероятность ошибок маршрутизации при остановке, но сама
по себе не гарантирует отсутствие потерянных запросов.

У worker задано `terminationGracePeriodSeconds: 300`. **Это только время,
предоставленное процессу до принудительного SIGKILL, а не реализация drain.**
Текущий код worker не обрабатывает SIGTERM для завершения текущей задачи.
Поэтому гарантированное ожидание окончания LLM-запроса одним изменением chart
не реализовано. Неподтвержденное сообщение может быть повторно доставлено;
существующая логика worker защищает уже сохранённые шаги от повторной генерации.

## Размещение API и worker

`app.nodeSelector`, `app.affinity`, `app.tolerations` и соответствующие поля
`worker.*` управляют размещением независимо. Непустые значения имеют приоритет
над прежними общими `nodeSelector`, `affinity`, `tolerations` в корне values.

По умолчанию выбран `kubernetes.io/os: linux`, а preferred pod anti-affinity
старается размещать реплики одного компонента на разных узлах. Правило мягкое:
оно не оставит Pod Pending только из-за отсутствия второго подходящего узла.
Селекторы anti-affinity учитывают имя компонента и Helm release. Поля affinity
обрабатываются через `tpl`, поэтому в основном values сохранены шаблоны имён.

Для демонстрации nodeSelector администратор может добавить учебную метку узлу,
а затем студент меняет `worker.nodeSelector` в основном `values.yaml`:

```yaml
worker:
  nodeSelector:
    training-pool: workers
  tolerations:
    - key: training-workload
      operator: Equal
      value: demo
      effect: NoSchedule
```

Такой selector требует узел с меткой `training-pool=workers`. Toleration
разрешает размещение на узле с соответствующим taint, но не направляет Pod
на этот узел. Метки и taints устанавливает администратор; chart их не меняет.
Без подходящих узлов Deployment останется с Pending Pod — причина видна
в `kubectl describe pod`. Для экспериментов с required node affinity или
required anti-affinity менять соответствующий блок `affinity` в основном values.

Источники: [Kafka scaler KEDA](https://keda.sh/docs/2.21/scalers/apache-kafka/),
[PDB](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/),
[завершение Pod](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination).
## Canary API через Argo Rollouts

API создаётся как `Rollout`, worker остаётся `Deployment` с KEDA. Нужны Argo Rollouts
и Prometheus с существующим ServiceMonitor `demo-api`; Istio не требуется.
Внешний HTTPRoute направляет запросы в `demo-app-stable` и `demo-app-canary`.
Селекторами этих Service управляет Rollouts. Gateway API plugin меняет веса
backendRefs в HTTPRoute, Envoy Gateway применяет их к HTTP-трафику независимо
от количества pod. На небольшой выборке фактическая доля запросов может отличаться.
Общий Service `demo-app` сохранён для Prometheus и внутренних обращений ко всем
готовым pod API. ServiceMonitor исключает два traffic Service, чтобы метрики
каждого pod собирались один раз.

Настройки находятся в основном `values.yaml`, в `app.rollout`. Последовательность:
10% → ожидание 60 секунд → inline-анализ → 50% → ожидание 60 секунд →
inline-анализ → 100%. AnalysisTemplate
`demo-app-canary` выполняет по три измерения с интервалом 15 секунд:

- canary pod доступен для сбора метрик (`up = 1`);
- доля HTTP 5xx за последнюю минуту не выше 5%.

Анализ выбирает только pod новой ревизии по `canary-hash`. Запросы `/metrics`
не учитываются в доле ошибок; `/health` от probes обеспечивает базовый трафик.
Пустые данные, отсутствие запросов и NaN не считаются успехом. Это начальная
проверка HTTP-доступности, а не проверка бизнес-сценария: для неё нужен целевой
нагрузочный сценарий. Гистограммы задержек в приложении пока нет.

При неуспешном анализе обновление прерывается, контроллер восстанавливает число
stable pod. Git и желаемый образ автоматически не откатываются. Первое создание
Rollout устанавливает исходную stable-версию и пропускает canary-шаги; анализ
запускается при следующих изменениях pod template.

Для практики поменяйте `app.image.tag` или `app.rollout.revision`, закоммитьте,
отправьте изменения и синхронизируйте приложение в Argo CD. Worker использует
отдельный Deployment и не перезапускается от изменения `app.rollout.revision`.

```bash
kubectl get rollouts,analysistemplates,analysisruns -n demo
kubectl describe rollout demo-app -n demo
kubectl get analysisruns -n demo -w
kubectl describe analysisrun <имя-запуска> -n demo
```

С установленным плагином:

```bash
kubectl argo rollouts get rollout demo-app -n demo --watch
kubectl argo rollouts retry rollout demo-app -n demo
```

При миграции со старого Deployment используйте Argo CD sync option
`PruneLast=true`: новый Rollout должен стать Healthy до удаления старого Deployment.
У Rollout есть дополнительный selector `app.kubernetes.io/component: api`,
поэтому он не подхватывает ReplicaSet прежнего Deployment. Service и PDB сохраняют
общие selector labels, действующие для обеих групп pod во время миграции.

Плагин закреплён в `../kubepractice/argo-rollouts/values.yaml`; право изменения
HTTPRoute `demo/demo-app` выдано через `demo-gateway-rbac.yaml`.
Argo CD игнорирует управляемые Rollouts веса HTTPRoute, временную метку плагина
и hash в селекторах stable/canary Service. Настройки Application сохранены в
`../kubepractice/argocd/demo-app-hpa-patch.yaml`.
При первом переходе с одного backend на два нужно инициализировать новую
структуру HTTPRoute до включения игнорирования весов при Sync. Иначе
`RespectIgnoreDifferences` может сохранить прежний массив backendRefs.

## Kafka в demo

Чарт разворачивает один Kafka 4.3.2 broker/controller в режиме KRaft, без Strimzi и ZooKeeper.
Шаблон: `templates/kafka.yaml`; настройки: `kafka.*` в основном `values.yaml`.
API, worker и KEDA используют `demo-app-kafka.demo.svc.cluster.local:9092`.
Для другой release/namespace измените `kafka.bootstrapServers` соответственно.
Топик `todos-created` создаётся автоматически с двумя партициями и replication factor 1.

Брокер запрашивает 100m CPU / 384Mi RAM, лимиты 500m / 768Mi, heap 256–384Mi.
PVC 2Gi использует `local-path` и сохраняется при удалении StatefulSet.
Данные привязаны к ноде; репликации и отказоустойчивости брокера нет.
Retention — 24 часа, до 256Mi на партицию; размер local-path PVC не является дисковой квотой.
Внешнего порта нет, аутентификация и TLS для учебного брокера отключены.

Kafbat остаётся в namespace `kafka`: https://kafka.kubepractice.ru, подключён к брокеру demo.
Старый Strimzi-кластер и его Argo Applications удалены. Его PV/PVC сохранены для восстановления,
старые сообщения и offsets не переносятся в новый брокер. PostgreSQL приложения остаётся прежней.
`infrastructure/kafka/` содержит только сохранённые старые тома и маршрут UI.
