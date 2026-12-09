# Практическая работа №15

k3d devops15, Nginx и Argo CD. Манифесты приложения: `k8s/`; Application: `argocd/`. После подключения Argo CD изменения выполняются через Git.

Проверка: `kubectl --context k3d-devops15 -n devops-demo get deploy,pods,svc`; HTTP: `kubectl --context k3d-devops15 -n devops-demo exec deploy/demo-web -- wget -qO- http://demo-web/`.
