# Docker i Kubernetes w praktyce — karta dostępowa

Mieczysław Samsonik · login **mieczyslaw**

> **Karta jest tylko dla Ciebie:** zawiera hasło do konta AWS. Nie wklejaj go na czat ani na zrzuty ekranu.
> Zapisz ją w katalogu głównym sklonowanego repo jako `karta.md` — ten plik jest w `.gitignore`, więc nie trafi do gita, a w VS Code masz ją pod ręką (podgląd: `Ctrl+Shift+V` / `Cmd+Shift+V`).
> Zapomniane hasło zgłoś prowadzącemu, dostaniesz nowe.

## 1. Twoje dane

| | |
|---|---|
| Repo z ćwiczeniami | <https://github.com/dawid-marniok/kubernetes-w-praktyce> |
| Login (dni 1–5) | `mieczyslaw` — ten sam login to Twój namespace w klastrze od dnia 2 |
| `<REJESTR>` w labach | `574921529806.dkr.ecr.eu-central-1.amazonaws.com/mieczyslaw` |
| Region AWS | `eu-central-1` (Frankfurt) |
| Konsola AWS | <https://574921529806.signin.aws.amazon.com/console> |
| Account ID | `574921529806` |
| Użytkownik IAM | `mieczyslaw` |
| Hasło startowe | `2Q5LEMqWs$p#WB!4+BT4` — przy pierwszym logowaniu ustawisz własne |
| Klaster Kubernetes (dni 2–5) | `k8s-sages` |
| Twoja przestrzeń w rejestrze | `mieczyslaw/…` — repozytorium, np. `mieczyslaw/node-app`, tworzy się samo przy pierwszym `docker push` |

Jedno konto AWS służy do wszystkiego: rejestr obrazów (dzień 1), klaster (dni 2–5) i konsola. Wysyłasz i pobierasz obrazy tylko w swojej przestrzeni `mieczyslaw/`, a w klastrze pracujesz w namespace `mieczyslaw`. W konsoli możesz oglądać (bez zmian) całe konto: EKS (też pody i inne zasoby w zakładce *Resources*), ECR, EC2, VPC, Load Balancery, CloudWatch (region w prawym górnym rogu: Frankfurt). Konto wygasa po szkoleniu.

## 2. Narzędzia

| Narzędzie | Kiedy | macOS | Windows (PowerShell) | Linux / WSL |
|---|---|---|---|---|
| **Docker Desktop** (Linux: Docker Engine) | dzień 1, od rana | `brew install --cask docker-desktop` albo [docker.com](https://www.docker.com/products/docker-desktop/) | `wsl --install`, restart, `winget install -e --id Docker.DockerDesktop` | [docs.docker.com/engine/install](https://docs.docker.com/engine/install/) |
| **git** | dzień 1 | `xcode-select --install` | `winget install -e --id Git.Git` | `sudo apt install git` |
| **AWS CLI v2**, wersja **2.32 lub nowsza** | dzień 1, przed lab03 | `brew install awscli` | `winget install -e --id Amazon.AWSCLI` | poniżej |
| **kubectl** | dzień 2 | `brew install kubectl` | `winget install -e --id Kubernetes.kubectl` | poniżej |
| **Helm** | dzień 5 | `brew install helm` | `winget install -e --id Helm.Helm` | [helm.sh/docs/intro/install](https://helm.sh/docs/intro/install/) |
| Edytor: **VS Code** (zalecany) | dzień 1 | `brew install --cask visual-studio-code` | `winget install -e --id Microsoft.VisualStudioCode` | [code.visualstudio.com](https://code.visualstudio.com/) |

Do VS Code warto dodać rozszerzenia Docker i Kubernetes. Pełna lista, co i kiedy: `setup/README.md` w repo.
Windows: po instalacji przez `winget` otwórz nowe okno terminala. **`aws` i `kubectl` muszą być w tym samym środowisku** — oba w PowerShellu albo oba w WSL — bo `kubectl` przy każdym poleceniu woła `aws` po token do klastra.

Linux / WSL: AWS CLI i kubectl

```bash
curl -sSLo awscliv2.zip https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip
unzip -q awscliv2.zip && sudo ./aws/install

curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/
```

Repo z ćwiczeniami i sprawdzenie stanowiska przed dniem 1:

```bash
git clone https://github.com/dawid-marniok/kubernetes-w-praktyce.git
cd kubernetes-w-praktyce
bash setup/sprawdz-dzien-1.sh
```

## 3. Logowanie do AWS (rano każdego dnia)

```bash
aws configure set region eu-central-1 --profile szkolenie    # raz
aws login --profile szkolenie
```

1. CLI otworzy przeglądarkę. Jeśli jesteś tam zalogowany do innego konta AWS (np. firmowego), wybierz *Sign in to a different account*.
2. Wybierz **IAM user**, wpisz Account ID `574921529806`, użytkownika `mieczyslaw` i hasło z punktu 1.
3. Za pierwszym razem ustaw nowe hasło i je zapamiętaj.
4. Potwierdź dostęp dla CLI. W terminalu pojawi się informacja o zalogowaniu.

Bez przeglądarki na tym komputerze (WSL, SSH): `aws login --profile szkolenie --remote` — CLI pokaże adres do otwarcia w dowolnej przeglądarce, a po zalogowaniu wklejasz kod z powrotem do terminala.

```bash
aws sts get-caller-identity --profile szkolenie   # "Arn": "...:user/szkolenie/mieczyslaw"
```

CLI dostaje tylko tymczasowe poświadczenia i odświeża je sam. Na dysku nie zostaje żaden stały klucz.

## 4. Rejestr obrazów (dzień 1, przed lab03)

Logowanie Dockera do rejestru — każdego dnia rano, hasło ważne 12 h (działa też w PowerShellu):

```bash
aws ecr get-login-password --profile szkolenie --region eu-central-1 | docker login --username AWS --password-stdin 574921529806.dkr.ecr.eu-central-1.amazonaws.com
```

✅ `Login Succeeded`

Wysłanie obrazu:

```bash
docker build --platform linux/amd64 -t 574921529806.dkr.ecr.eu-central-1.amazonaws.com/mieczyslaw/node-app:1.0.0 .
docker push 574921529806.dkr.ecr.eu-central-1.amazonaws.com/mieczyslaw/node-app:1.0.0
aws ecr describe-images --profile szkolenie --region eu-central-1 --repository-name mieczyslaw/node-app
```

`--platform linux/amd64` jest ważne na Macach z procesorem M, bo węzły klastra mają procesory x86. Tag zawsze z wersją (`1.0.0`), nie `latest`.

Wynik skanu podatności (dzień 1, temat bezpieczeństwa):

```bash
aws ecr describe-image-scan-findings --profile szkolenie --region eu-central-1 --repository-name mieczyslaw/node-app --image-id imageTag=1.0.0
```

## 5. Klaster Kubernetes (dzień 2, rano)

Do klastra logujesz się tym samym kontem AWS, bez żadnego pliku od prowadzącego. Raz, po `aws login`:

```bash
aws eks update-kubeconfig --name k8s-sages --region eu-central-1 --profile szkolenie --alias szkolenie
kubectl config set-context szkolenie --namespace=mieczyslaw
kubectl config use-context szkolenie
```

Polecenie dopisuje kontekst `szkolenie` do `~/.kube/config` (Twoje inne konteksty zostają). Sprawdzenie:

```bash
kubectl auth whoami                          # Username: mieczyslaw
kubectl get pods                             # No resources found in mieczyslaw namespace.
kubectl auth can-i create deployments        # yes
kubectl auth can-i create pods -n kube-system   # no — i tak ma być
```

Obrazy wysłane do rejestru w dniu 1 klaster pobierze sam, bez dodatkowego logowania.

## Najczęstsze błędy

| Objaw | Co zrobić |
|---|---|
| `aws: command not found` | AWS CLI niezainstalowane albo stare okno terminala: otwórz nowe |
| `Invalid choice … 'login'` | AWS CLI starsze niż 2.32: zaktualizuj (`brew upgrade awscli` · `winget upgrade -e --id Amazon.AWSCLI` · Linux: `sudo ./aws/install --update`) |
| strona AWS `400 Bad Request` po wybraniu sesji | stara sesja konsoli w przeglądarce: *Sign into new session* → *Continue to sign in* → *Continue* i dane z karty (albo okno prywatne). Dalej 400 (też z `--remote`) → zaktualizuj AWS CLI do najnowszej wersji (polecenia wiersz wyżej); 2.32.x bywa już odrzucane |
| przeglądarka się nie otwiera / zawiesza po zalogowaniu | `aws login --profile szkolenie --remote`; dalej nie działa (firmowe proxy) → napisz do prowadzącego, dostaniesz klucz (plan B) |
| `Unable to locate credentials` / `expired` | brak `--profile szkolenie` w poleceniu albo sesja wygasła: powtórz punkt 3 |
| `no basic auth credentials` / `authorization token has expired` przy `docker push` | powtórz `docker login` z punktu 4 (hasło wygasa po 12 h) |
| `denied: ... not authorized` / `name unknown` | obraz poza Twoją przestrzenią: nazwa musi zaczynać się od `574921529806.dkr.ecr.eu-central-1.amazonaws.com/mieczyslaw/` |
| `kubectl`: `error: You must be logged in to the server (Unauthorized)` / `getting credentials: exec: executable aws failed` | sesja AWS wygasła: `aws login --profile szkolenie` i ponów polecenie |
| `kubectl`: `exec: "aws": executable file not found` | `kubectl` nie widzi `aws`: oba w tym samym terminalu/środowisku (Windows: oba w PowerShellu albo oba w WSL) |
| `kubectl`: `can-i create deployments` → `no` | zły namespace w kontekście: `kubectl config set-context szkolenie --namespace=mieczyslaw` |
| `kubectl`: `Unable to connect … i/o timeout` | firmowy VPN/proxy blokuje adres klastra — spróbuj bez VPN i daj znać na czacie |
| `Cannot connect to the Docker daemon` | Docker Desktop nie jest uruchomiony |
