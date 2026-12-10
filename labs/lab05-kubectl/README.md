# Lab 05 — Rozpoznaj swój klaster z kubectl

**Cel:** wiesz, z jakim klastrem rozmawiasz (kontekst, namespace, wersja, węzły), umiesz zapytać API o dostępne typy zasobów i znaleźć w zdarzeniach powód problemu.
**Środowisko:** wspólny klaster, Twój namespace = Twój login (ustawiony w kontekście na początku dnia). Nie piszesz `-n`.

Pliki startowe w tym katalogu: `lab05-ping.yaml` (zwykły pod), `lab05-zly.yaml` (pod z celowym błędem).

> Na Windows komendy uruchamiaj w Git Bash, tak jak w dniu 1: `wc`, `grep` i `head` są tam dostępne.

---

## Poziom podstawowy

### Krok 1. Kontekst i namespace
```bash
kubectl config current-context
kubectl config get-contexts
kubectl config view --minify
```
- Który kontekst ma gwiazdkę? Jaki namespace jest w nim ustawiony?
- Jeśli kolumna `NAMESPACE` jest pusta: `kubectl config set-context --current --namespace=<login>`.

⚠ Nie uruchamiaj na udostępnionym ekranie `kubectl config view --raw` — pokazuje klucze i tokeny.

**Szybciej: `kubectx` i `kubens`** (opcjonalnie). Dwa małe narzędzia do przełączania kontekstu i domyślnego namespace'u — to samo co `kubectl config use-context` i `set-context --current --namespace=…`, tylko krócej.
```bash
# instalacja: macOS  brew install kubectx  ·  Windows  winget install -e --id ahmetb.kubectx  (kubens: ahmetb.kubens)  ·  Linux/WSL  sudo apt install kubectx
kubectx                 # lista kontekstów, bieżący podświetlony
kubectx szkolenie       # przełącz na klaster szkoleniowy
kubectx -               # wróć do poprzedniego kontekstu
kubens                  # lista namespace'ów
kubens <login>          # ustaw domyślny namespace w bieżącym kontekście
```
Jako wtyczki `kubectl` (przez [krew](https://krew.sigs.k8s.io/)): `kubectl krew install ctx ns` → `kubectl ctx`, `kubectl ns`. Bieżący kontekst i namespace w prompcie terminala pokaże np. `kube-ps1` albo `starship`.

### Krok 2. Wersja i API
```bash
kubectl version
kubectl api-resources | wc -l
kubectl api-resources --namespaced=false
kubectl explain pod.spec
kubectl explain deployment.spec.strategy
```
- Zapisz **wersję serwera** (`Server Version`). Wersję samego klienta pokazuje `kubectl version --client`.
--
Client Version: v1.37.3
Kustomize Version: v5.8.1
Server Version: v1.35.9-eks-91f89a9
Warning: version difference between client (1.37) and server (1.35) exceeds the supported minor version skew of +/-1
--

- Ile typów zasobów zna klaster? Które z nich **nie** należą do żadnego namespace?
- Co oznaczają pola `type` i `rollingUpdate` w strategii Deploymentu?

### Krok 3. Zdarzenia
> **Pod** poznasz dokładnie w następnym temacie. Na potrzeby tego kroku traktuj go po prostu jak kontener. Pliki są gotowe, nie musisz ich czytać ani rozumieć: pody są tu tylko po to, żeby w klastrze coś się wydarzyło i było co oglądać w zdarzeniach.

Utwórz dwa pody — jeden zadziała, drugi nie:
```bash
kubectl apply -f lab05-ping.yaml -f lab05-zly.yaml
kubectl get pods
```
Po ok. 20 s przejrzyj zdarzenia:
```bash
kubectl get events --sort-by=.lastTimestamp
kubectl events --for pod/lab05-ping
kubectl events --types=Warning
kubectl get events --field-selector type=Warning
```
- Jakie kroki przeszedł `lab05-ping` od `Scheduled` do `Started`?
- Jaki jest powód problemu z `lab05-zly`? Znajdź go w zdarzeniach, nie w `get pods`.

--
 Failed to pull image "busybox:0.0-nie-ma-takiego": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/library/busybox:0.0-nie-ma-takiego": failed to resolve reference "docker.io/library/busybox:0.0-nie-ma-takiego": docker.io/library/busybox:0.0-nie-ma-takiego: not found
 --

### Krok 4. Węzły i Twoje limity
```bash
kubectl get nodes -o wide
kubectl auth can-i create deployments
kubectl describe resourcequota
```
- Odczytaj kolumny `VERSION`, `CONTAINER-RUNTIME`, `INTERNAL-IP`.
- Ile CPU i pamięci możesz jeszcze zarezerwować w swoim namespace?

--
samsmie@DESKTOP-HPG9:/mnt/c/DANE/szkolenie/git/kubernetes-w-praktyce/labs/lab05-kubectl$ kubectl get nodes -o wide
NAME                                            STATUS   ROLES    AGE   VERSION               INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                        KERNEL-VERSION                     CONTAINER-RUNTIME
ip-10-42-13-39.eu-central-1.compute.internal    Ready    <none>   26h   v1.35.9-eks-9adbfea   10.42.13.39    <none>        Amazon Linux 2023.12.20261118   6.12.115-140.210.amzn2023.x86_64   containerd://2.3.7+unknown
ip-10-42-18-121.eu-central-1.compute.internal   Ready    <none>   26h   v1.35.9-eks-9adbfea   10.42.18.121   <none>        Amazon Linux 2023.12.20261118   6.12.115-140.210.amzn2023.x86_64   containerd://2.3.7+unknown
ip-10-42-35-142.eu-central-1.compute.internal   Ready    <none>   26h   v1.35.9-eks-9adbfea   10.42.35.142   <none>        Amazon Linux 2023.12.20261118   6.12.115-140.210.amzn2023.x86_64   containerd://2.3.7+unknown
samsmie@DESKTOP-HPG9:/mnt/c/DANE/szkolenie/git/kubernetes-w-praktyce/labs/lab05-kubectl$ kubectl auth can-i create deployments
yes
samsmie@DESKTOP-HPG9:/mnt/c/DANE/szkolenie/git/kubernetes-w-praktyce/labs/lab05-kubectl$ kubectl describe resourcequota
Name:                   kursant
Namespace:              mieczyslaw
Resource                Used  Hard
--------                ----  ----
limits.cpu              100m  3
limits.memory           64Mi  4Gi
persistentvolumeclaims  0     6
pods                    2     25
requests.cpu            20m   1
requests.memory         32Mi  2Gi
requests.storage        0     30Gi
services                0     10
services.loadbalancers  0     1
services.nodeports      0     3
--

**SUKCES:** na czacie wersja serwera, runtime węzłów (np. `containerd://2.x`) i liczba typów zasobów z `api-resources`.

Server Version: v1.35.9-eks-91f89a9
containerd://2.3.7+unknown
193

---

## Dla chętnych

1. Wyciągnij tylko potrzebne dane, bez przewijania:
   ```bash
   kubectl get nodes -o custom-columns=NAZWA:.metadata.name,WERSJA:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion
   kubectl get pod lab05-ping -o jsonpath='{.spec.nodeName}{" "}{.status.podIP}{"\n"}'
   ```
2. Czego Ci nie wolno? `kubectl auth can-i --list` — porównaj z sąsiadem z czatu.
3. Surowe API: `kubectl get --raw /version` i `kubectl get --raw /api/v1/namespaces/<login>/pods | head -c 300`. To samo, co robi `kubectl get`, tylko bez formatowania.
4. `kubectl api-versions | grep -E 'apps|networking|gateway'` — które grupy API są na klastrze? Czy jest `gateway.networking.k8s.io`?

---

## Wskazówki
- Jak działa klaster (architektura, droga od `kubectl apply` do kontenera, ruch do podów) na diagramach: otwórz w przeglądarce [`docs/k8s/02-podstawy/jak-dziala-kubernetes.html`](../../docs/k8s/02-podstawy/jak-dziala-kubernetes.html).
- Brak zdarzeń? W nowym namespace jeszcze nic się nie wydarzyło — zrób krok 3. Zdarzenia znikają po godzinie.
- `kubectl get events` sortuje „jak leci”; `kubectl events` od razu po czasie i ma wygodne `--for` i `--types`.
- Filtr po czasie w `--field-selector` nie działa (pola czasu nie są wspierane w selektorze). Do „ostatnich minut” wystarczy `--sort-by=.lastTimestamp` i koniec listy.
- `kubectl explain` pokazuje dokumentację z Twojego klastra, w jego wersji. `kubectl explain pod.spec.containers --recursive | less` — całe drzewo pól.

## Sprzątanie
```bash
kubectl delete -f lab05-ping.yaml -f lab05-zly.yaml
```
