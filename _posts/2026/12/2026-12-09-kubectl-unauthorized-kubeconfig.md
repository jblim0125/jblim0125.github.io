---
layout: post
title: "kubectl 401 Unauthorized 진단과 kubeconfig 복구"
author: jblim0125
date: 2026-12-09
category: 2026
tags: [Kubernetes, kubectl, kubeadm, Troubleshooting]
---

특정 사용자 환경에서 `kubectl`을 실행하자 API 그룹 목록을 가져오지 못한다는 메시지가 여러 번 반복됐다. 같은 컨트롤 플레인에서 kubeconfig를 `/etc/kubernetes/admin.conf`로 지정했을 때는 인증에 성공했다. 두 설정을 비교해 문제 범위를 좁히고, 정상 관리자 설정으로 접속을 복구하는 과정을 정리했다.

## 처음 나온 오류

```text
E1209 17:37:11.962284 1945917 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: the server has asked for the client to provide credentials"
```

`kubectl`은 API 서버에 어떤 API 그룹과 리소스가 있는지 조회한다. `memcache.go`는 그 조회 중 오류를 기록한 위치다. 메시지에서 볼 부분은 `the server has asked for the client to provide credentials`다. 서버가 요청을 인증하지 못했을 때 반환하는 `401 Unauthorized`에 해당한다. 인증에 성공한 사용자가 특정 리소스를 조회할 권한이 없으면 보통 `403 Forbidden`이 반환된다. [Kubernetes API 접근 제어](https://kubernetes.io/docs/concepts/security/controlling-access/)

## 실패한 셸에서 kubeconfig 확인

기존 명령을 실행한 사용자와 셸에서 아래 명령을 한 줄씩 실행한다. 원래 명령에 `--kubeconfig`나 `--context`를 지정했다면 진단할 때도 같은 값을 사용한다.

```bash
id -un
printf 'KUBECONFIG=%s\n' "${KUBECONFIG:-$HOME/.kube/config}"
kubectl config current-context
kubectl config view --minify -o jsonpath='{.contexts[0].context.user}{"\n"}'
kubectl config view --minify -o jsonpath='{.users[0].user.exec.command}{"\n"}'
kubectl auth whoami
```

확인한 경로는 `/root/.kube/config`였고, context는 `kubernetes-admin@cluster.local`, kubeconfig의 사용자 항목 이름은 `kubernetes-admin`이었다. `exec.command`는 비어 있었고, `kubectl auth whoami`는 `error: You must be logged in to the server (Unauthorized)`를 반환했다. kubeconfig의 사용자 이름은 자격 증명 항목을 고르는 이름이다. 서버가 인식한 사용자는 `whoami`가 성공했을 때 확인할 수 있다. 명령을 복사한 뒤 나온 `-: 명령을 찾을 수 없습니다`는 셸이 `-`를 별도 명령으로 해석한 오류였다. [Kubernetes kubeconfig 접속 확인](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-single-cluster/)

## kubeadm의 admin.conf와 비교

컨트롤 플레인에서 kubeadm이 생성한 관리자 설정을 직접 지정했다.

```bash
kubectl --kubeconfig=/etc/kubernetes/admin.conf auth whoami
kubeadm certs check-expiration
```

`admin.conf`로 인증은 성공했다. `whoami`에 `Username`은 `kubernetes-admin`, `Groups`는 `[kubeadm:cluster-admins system:authenticated]`로 표시됐다. `kubeadm certs check-expiration`에서 `admin.conf`의 만료일은 **2027년 10월 23일 05:07 UTC**였고, 확인 당시 317일 남아 있었다. `clusterDNS` 권장값과 설정값이 다르다는 경고도 나왔지만, 정상 관리자 설정으로 API 서버에 인증할 수 있었다.

두 결과로 확인한 것은 `/etc/kubernetes/admin.conf`가 유효하고, 기본 설정으로 실행한 요청은 인증에 실패했다는 점이다. `kubeadm certs check-expiration`은 `/etc/kubernetes/admin.conf`의 인증서를 검사하므로, 그 결과만으로 `/root/.kube/config`에 들어 있는 인증서의 만료일을 알 수는 없다. 기존 인증서가 만료된 복사본인지 확인하려면 아래처럼 문제 파일의 클라이언트 인증서를 직접 검사한다. [kubeadm 인증서 만료 확인](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/#certificate-expiry-and-management)

```bash
kubectl --kubeconfig=/root/.kube/config config view --raw --minify --flatten \
  -o jsonpath='{.users[0].user.client-certificate-data}' |
  base64 -d | openssl x509 -noout -subject -dates
date -u
```

`notAfter`가 현재 UTC 시간보다 이전이면 클라이언트 인증서가 만료된 것이다. 인증서가 유효하다면 두 파일의 활성 context가 같은 API 서버를 가리키는지 `kubectl --kubeconfig=<파일> config view --minify`로 확인한다. `--raw`는 민감한 설정도 표시할 수 있으므로, 위 예제처럼 공개 인증서 필드만 추출한다. [kubectl config view 옵션](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_view/)

## 정상 관리자 설정으로 복구

확인된 복구 방법은 컨트롤 플레인에서 `--kubeconfig=/etc/kubernetes/admin.conf`로 정상 파일을 지정하는 것이다. 기본 경로까지 복구하려면 먼저 기존 파일을 명시해 `401`이 재현되는지, 다른 클러스터의 context가 함께 들어 있는지 확인한다.

```bash
kubectl --kubeconfig=/root/.kube/config auth whoami
kubectl --kubeconfig=/root/.kube/config config get-contexts
```

`/root/.kube/config`가 이 클러스터 전용인 경우 아래처럼 기존 파일을 백업하고 유효한 `admin.conf`로 갱신할 수 있다. 명령은 컨트롤 플레인의 `root` 셸 기준이다. 여러 클러스터의 context가 들어 있다면 기존 파일을 보존하고 `--kubeconfig`로 정상 파일을 지정한다. 일반 사용자는 관리자가 해당 사용자와 권한 범위에 맞게 발급한 kubeconfig를 사용한다. [kubeadm 관리자 kubeconfig 갱신](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/#copying-the-administrator-certificate-optional) · [kubeadm 사용자별 kubeconfig 발급](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/#generating-kubeconfig-files-for-additional-users)

```bash
kubeconfig_backup=$(mktemp /root/.kube/config.backup.XXXXXX) &&
  cp /root/.kube/config "$kubeconfig_backup" &&
  printf '백업 경로 %s\n' "$kubeconfig_backup" &&
  install -m 0600 /etc/kubernetes/admin.conf /root/.kube/config &&
  kubectl --kubeconfig=/root/.kube/config auth whoami
```

갱신 후에는 파일을 명시한 `whoami`와 함께 옵션 없이 `kubectl auth whoami`도 실행한다. 기본 명령에서도 `kubernetes-admin`으로 나오면 처음 실패했던 명령을 다시 실행한다. 파일을 지정했을 때만 성공하면 원래 셸의 `KUBECONFIG`나 명령에 붙은 `--context`를 다시 확인한다.
