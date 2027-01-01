# 노드 사전 점검 (Ansible)

클러스터를 올리기 전에 노드가 스펙대로 왔는지 읽어서 표로 만든다. 구축 뒤에도 같은 것을 다시 돌려 달라진 곳을 찾는다.

점검은 노드를 바꾸지 않는다. 바꾸는 일은 `prepare.yml`(점검 도구 설치)과 `remediate.yml`(기준 적용)에만 있다.

> 무엇을 왜 보는지는 [NODE-PRECHECK.md](https://github.com/sd50712321/nexus-to-harbor-cnpg-lab/blob/main/kubespray-cluster/NODE-PRECHECK.md) 에 있다. 이 저장소는 그것을 자동으로 읽는 도구다.

## 1. 생각하는 방식

세 가지를 따로 둔다.

| 무엇 | 어디 | 누가 바꾸나 |
|---|---|---|
| 항목 (무엇을 어떻게 읽나) | `roles/precheck_*/vars/main.yml` | 항목을 늘릴 때 |
| 기대값 (얼마여야 하나) | `group_vars/` | 스펙이 바뀔 때 (PR) |
| 실행 (읽고, 판정하고, 쓰기) | `roles/precheck_common`, `roles/precheck_report` | 거의 안 바꾼다 |

항목 하나는 목록의 한 칸이다. task 를 항목마다 새로 쓰지 않는다.

값을 읽는 길은 둘이고, 되도록 첫째를 쓴다.

| 칸에 적는 것 | 값이 오는 곳 | 언제 |
|---|---|---|
| `value` | Ansible 이 이미 읽어 둔 facts (`setup`, `service_facts`, `package_facts`, `getent`) | 빌트인으로 읽을 수 있는 것 전부 |
| `cmd` | 노드에서 돌린 명령의 출력 | 빌트인이 없는 것만 (NVMe SMART, ethtool, LACP, BMC, sysctl 값) |

```yaml
- id: base.kernel       # 결과 표의 열 이름
  name: kernel
  kind: B               # A 기록 / B 설정 대조 / C 상태 측정 / D 노드 밖·노드 간
  value: "{{ ansible_facts.kernel | default('') }}"

- id: os.thp
  name: thp
  kind: B
  cmd: sed 's/.*\[\(.*\)\].*/\1/' /sys/kernel/mm/transparent_hugepage/enabled
```

기대값은 항목 id 로 찾는다.

```yaml
precheck_expect:
  base.kernel: {regex: "^6\\."}
```

기대값이 없는 항목은 판정 없이 기록만 한다.

적용은 빌트인 모듈로만 한다. 점검과 적용은 같은 변수를 읽는다.

| 변수 | 점검 | 적용 role | 모듈 |
|---|---|---|---|
| `node_sysctl` | `os.sysctl.*` | `node_sysctl` | `ansible.posix.sysctl` |
| `node_kernel_modules` | `os.modules_missing`, `os.modules_unavailable` | `node_kernel_modules` | `community.general.modprobe` |
| `node_packages` | `os.pkgs_missing` | `node_packages` | `ansible.builtin.dnf` |

`remediate.yml --check --diff` 를 돌리면 아무것도 바꾸지 않고 기준과 다른 곳이 `changed` 로 나온다.

### 이 도구가 맡는 것과 맡지 않는 것

| 용도 | 맞는 도구 |
|---|---|
| 구축 전 사전 점검 (한 번) | 이 도구 |
| 설정이 기준과 같은가 (주기 점검) | 이 도구 + AWX 스케줄 |
| 무엇이 들어와 있나 (자산 기록) | 이 도구 (facts) |
| 지금 상태가 어떤가 (추이, 알림) | 메트릭 수집기 (node_exporter, Prometheus) |

kind 가 C 인 항목(load, cpu %, 오류 누적, 온도)은 돌린 순간의 값 하나다. 사전 점검 때 "지금 이상이 없는가" 를 보는 용도이고, 운영 중 감시를 대신하지 않는다.

## 2. 구조

```
precheck.yml                 점검 (읽기만)
prepare.yml                  준비 (노드를 바꾼다: 점검 도구 패키지 설치)
remediate.yml                적용 (노드를 바꾼다)
filter_plugins/precheck.py   판정, 노드 간 비교, CSV 만들기
collections/requirements.yml remediate.yml 이 쓰는 컬렉션
ansible.cfg, inventory.ini   예시. 쓰던 파일이 있으면 그것으로 덮어쓴다
group_vars/                  기대값 (처음에는 비어 있다)
examples/group_vars/         기대값 적는 법 예시 (읽히지 않는다)
roles/
  precheck_common/           공통: 읽기 + 판정
  precheck_base/             노드 기본          (항목 목록만 있다)
  precheck_compute/          CPU, 메모리        (항목 목록만 있다)
  precheck_disk/             디스크             (항목 목록만 있다)
  precheck_os/               OS, 보안, 커널     (항목 목록 + sysctl)
  precheck_network/          네트워크           (항목 목록만 있다)
  precheck_report/           전 노드 결과를 모아 파일로 쓰고 마지막에 한 번 실패 처리
  precheck_tools/            준비: 점검 도구 설치
  node_sysctl/               적용: sysctl
  node_kernel_modules/       적용: 커널 모듈
  node_packages/             적용: 패키지
```

영역 role 다섯 개는 항목 목록을 들고 `precheck_common` 을 부르기만 한다. 영역을 하나 더 만들 때는 이 모양을 복사한다.

## 3. 돌리기

### 짧게

```bash
./check                  # 전부
./check compute          # 영역 하나 (base, compute, disk, os, network)
./check compute wk1      # 노드 한 대만
./check cpu.model        # 항목 하나 (쉼표로 여럿)
```

`./check` 는 값을 화면에 찍고 FAIL 이 있어도 실패로 끝내지 않는다 (조회용). 아래의 `ansible-playbook` 명령을 대신 쳐 주는 것뿐이다.

### 쓰던 ansible.cfg 와 inventory.ini 로 바로 돌리기

이 저장소 맨 위의 `ansible.cfg` 와 `inventory.ini` 는 예시다. 이미 쓰는 파일이 있으면 같은 자리에 덮어쓰고 바로 돌린다.

```bash
cp <쓰던 곳>/ansible.cfg <쓰던 곳>/inventory.ini .
ansible-playbook precheck.yml -e precheck_fail_on_fail=false
```

- `ansible.cfg` 에 `inventory = inventory.ini` 가 없으면 명령에 `-i inventory.ini` 를 붙인다.
- 이 저장소가 `ansible.cfg` 에 기대는 설정은 없다. `roles/` 와 `filter_plugins/` 는 플레이북 옆에 있어서 설정 없이 찾는다.
- 인벤토리의 그룹 이름은 무엇이든 된다. 그룹별 값은 `group_vars/<그룹 이름>.yml` 로 둔다 (예: `group_vars/kube_node.yml`).
- 노드 간 대칭성은 같은 역할끼리 비교한다. 노드가 여러 그룹에 속하면 `precheck_group_order`(기본 `kube_control_plane`, `kube_node`, `etcd`) 순서에서 먼저 맞는 그룹으로 묶는다. 그룹 이름이 다르면 이 목록을 바꾼다.
- `precheck_expect_group` 을 부모 그룹(`k8s_cluster`)과 자식 그룹(`kube_node`) 양쪽에 적으면 자식 것만 남는다. 공통은 `all.yml` 의 `precheck_expect`, 역할별은 자식 그룹의 `precheck_expect_group` 에 적는다.
- `group_vars/all.yml` 은 비어 있다. 그래서 처음 돌리면 전 항목이 기록(INFO)만 되고, `remediate.yml` 은 아무것도 바꾸지 않는다. 기대값은 `examples/group_vars/` 를 보고 채운다.
- 디스크 이름(`precheck_os_disk`, `precheck_data_disks`, `precheck_data_mounts`)은 적지 않으면 노드마다 직접 찾는다: `/` 를 받치는 디스크가 OS 디스크, 나머지가 데이터 디스크다. 무엇으로 봤는지는 `disk.layout` 항목에 적힌다. 디스크 항목은 한 디스크만 보지 않는다: 용량·종류·스케줄러·파티션 표·by-path 는 디스크 전부를, 파일시스템·남은 공간·마운트 옵션은 실제 파일시스템 전부를 적는다. 노드의 디스크 전체는 `disk.all` 에 있다. `sda`, `sdb` 같은 이름은 노드마다 다를 수 있으니 되도록 적지 않는다.
- 하드웨어 RAID 뒤의 디스크는 OS 에 가상 디스크 하나로 보인다. 용량은 2진 단위로 나오고 (예: 1TB 는 약 931GB 로), 실제 드라이브 개수는 보이지 않는다.
- 점검은 `become: true` 로 돈다. 접속 계정이 sudo 를 쓸 수 있어야 한다.
- 환경이 여럿이면 인벤토리 파일을 나누고 `-i` 로 고른다. 환경마다 값이 다르면 그 환경의 그룹을 인벤토리에 만들고 `group_vars/<그룹>.yml` 에 적는다.

```bash
# 전부
ansible-playbook precheck.yml

# 영역만
ansible-playbook precheck.yml --tags os,network

# 항목만 (id 또는 id 의 앞부분)
ansible-playbook precheck.yml -e precheck_only=os.sysctl,disk.fs

# 노드만
ansible-playbook precheck.yml --limit wk1,wk2

# FAIL 이 있어도 실패로 끝내지 않기 (조회만)
ansible-playbook precheck.yml -e precheck_fail_on_fail=false

# 읽은 값을 화면에도 찍기 (노드 몇 대를 영역별로 볼 때)
ansible-playbook precheck.yml --tags base --limit wk1 -e precheck_show=true -e precheck_fail_on_fail=false
```

영역 태그는 `base`, `compute`, `disk`, `os`, `network` 다섯 개다.

결과는 `out/` 에 네 개가 생긴다 (`precheck_out_dir` 로 바꾼다).

| 파일 | 모양 | 쓰임 |
|---|---|---|
| `precheck-sheet.csv` | 노드 한 대가 한 줄. 열 이름과 순서가 점검 시트와 같다 | 점검 시트에 그대로 붙이기 |
| `precheck-wide.csv` | 노드 한 대가 한 줄, 항목 하나가 한 열 | 스프레드시트에 붙여 노드끼리 비교 |
| `precheck-long.csv` | 노드와 항목마다 한 줄 (판정, 기대값, 실제값) | FAIL 만 걸러 보기 |
| `precheck.json` | 원본 | 다른 도구에서 읽기 |

시트의 열 이름과 순서는 `roles/precheck_report/defaults/main.yml` 의 `precheck_sheet_columns` 에 있다. 시트의 한 열에 항목 여럿이 들어가면 한 칸에 ` / ` 로 이어 적고, 시트에 없는 항목은 id 를 열 이름으로 맨 뒤에 붙는다. 화면 출력과 나머지 파일의 항목 순서도 이 목록을 따른다.

판정은 네 가지다.

| 판정 | 뜻 |
|---|---|
| PASS | 기대값과 맞다 |
| FAIL | 기대값과 다르다 |
| INFO | 기대값이 없어 기록만 했다 |
| NA | 값을 못 읽었다. 값 자리에 이유가 괄호로 적힌다: `(도구 없음: ipmitool)`, `(precheck_dc 미설정)`, `(bond 없음)` |

NA 는 통과가 아니다. 도구가 없어서 NA 인 항목은 도구를 깔고, 변수가 비어서 NA 인 항목은 `group_vars` 에 값을 적고 다시 본다.
장치나 기능이 아예 없는 경우는 NA 가 아니라 값으로 적힌다 (`nvme없음`, `cpufreq없음`, `edac없음`, `없음`). 읽기는 된 것이고, 그 값이 맞는지는 기대값으로 판정한다.

### 점검 도구 깔기 (선택)

일부 항목은 기본 설치에 없을 수 있는 명령을 부른다 (`nvme`, `ipmitool`, `ethtool`, `lspci`, `dmidecode`). 없는 도구는 `base.tools_missing` 항목에 적히고, 그 도구에 기대는 항목은 NA 가 된다.

```bash
ansible-playbook prepare.yml --check    # 무엇이 깔릴지만 본다
ansible-playbook prepare.yml            # 깐다
```

| 변수 | 기본 | 뜻 |
|---|---|---|
| `precheck_tools` | `[nvme-cli, ipmitool, ethtool, pciutils, dmidecode, storcli]` | dnf 로 깔 도구 |
| `precheck_tools_extra` | `[]` | 더 깔 것 |
| `precheck_tools_lldpd` | `false` | `true` 면 `lldpd` 를 깔고 띄운다. 서비스가 하나 늘어난다 |

- 도구는 하나씩 깐다. 리포에 없는 것(`storcli` 는 제조사 도구라 OS 기본 리포에 없다)은 건너뛰고 마지막에 알린다.
- 점검 플레이북과 나눈 이유: `precheck.yml` 은 운영 중인 노드에도 돌리는데, 조회하려다 패키지가 깔리면 안 된다.
- 노드에서 dnf 리포에 닿아야 한다. 리포 접근 항목은 도구 없이도 읽히므로 순서는 리포 접근 확인, `prepare.yml`, `precheck.yml` 이다.
- 클러스터가 필요로 하는 패키지는 여기가 아니라 `node_packages` 에 적는다 (`remediate.yml` 이 깐다).

### 필요한 컬렉션

`precheck.yml` 과 `prepare.yml` 은 `ansible-core` 만 있으면 돈다. `remediate.yml` 은 `ansible.posix` 와 `community.general` 이 있어야 한다.

```bash
ansible-galaxy collection list | grep -E 'ansible.posix|community.general'   # 있는지
ansible-galaxy collection install -r collections/requirements.yml            # 없으면
```

폐쇄망에서는 Galaxy 에 닿지 않으므로 컬렉션 tarball 을 사내 저장소에 올려 두고 받거나, 컬렉션이 같이 들어 있는 `ansible` 패키지를 쓴다.

## 4. 기대값 적는 법

연산자 하나짜리 사전이다.

| 연산자 | 뜻 | 예 |
|---|---|---|
| `eq`, `ne` | 같다, 다르다 (글자로 비교) | `{eq: 0}` |
| `ge`, `le` | 이상, 이하 (숫자로 비교) | `{ge: 16}` |
| `in` | 목록 중 하나 | `{in: [madvise, never]}` |
| `regex` | 정규식에 걸린다 | `{regex: "^6\\."}` |
| `all_eq`, `all_ge`, `all_le` | `이름=값 이름=값` 꼴에서 값 전부에 적용 | `{all_le: 80}` |

어디에 적느냐에 따라 범위가 달라진다. 같은 id 가 겹치면 아래쪽이 이긴다.

| 변수 | 파일 | 범위 |
|---|---|---|
| `precheck_expect` | `group_vars/all.yml` | 전 노드 |
| `precheck_expect_group` | `group_vars/<그룹>.yml` | 그 그룹 |
| `precheck_expect_host` | `host_vars/<노드>.yml` | 그 노드 |

sysctl 은 따로 적지 않는다. `node_sysctl` 에 적은 값이 곧 기대값이고, 적용 role 도 같은 값을 읽는다.

```yaml
node_sysctl:
  net.ipv4.ip_forward: 1      # 점검: 1 인지 본다 / 적용: 1 로 넣는다
```

## 5. 항목 늘리기 (규약)

항목을 채우는 사람이나 도구는 이 규약만 지키면 된다. 공통 role 과 필터는 건드리지 않는다.

1. 해당 영역의 `roles/precheck_<영역>/vars/main.yml` 에 칸을 하나 더한다.
2. 먼저 facts 에 값이 있는지 본다 (`ansible -m setup <노드>` 로 확인). 있으면 `value` 로 쓴다. 없는 키를 만나도 실패하지 않게 `default('')` 나 `.get()` 을 붙인다. 빈 값이면 NA 가 된다. 왜 비었는지를 `na:` 에 한 줄로 적는다 (예: `na: precheck_dc 미설정`).
3. facts 에 없을 때만 `cmd` 를 쓴다. `cmd` 는 값을 한 줄로 낸다. 값을 못 읽으면 아무것도 내지 않는다 (그래야 NA 가 된다). `이름=` 처럼 값이 빈 채로 내지 않는다.
   - 기본 설치에 없을 수 있는 명령을 부르면 `need: <명령>` 을 적는다. 없으면 `(도구 없음: <명령>)` 으로 나온다.
   - 장치나 기능이 없는 것이 정상일 수 있으면 `|| echo <무엇>없음` 으로 값을 낸다.
4. 장치가 여럿이면 `이름=값 이름=값` 으로 낸다.
5. 노드끼리 같아야 하는 값이면 `sym: true` 를 붙인다. 같은 그룹 안에서 다르면 FAIL 이 난다.
6. 기대값이 있으면 group_vars 에 id 로 적는다.

명령을 만드는 동안은 항목이 하나씩 보이게 돌리면 편하다.

```bash
ansible-playbook precheck.yml --limit wk1 -e precheck_batch=false -e precheck_only=disk
```

## 6. 노드가 많을 때

읽는 방식이 둘이다. 결과는 같다.

| `precheck_batch` | 방식 | 접속 횟수 (노드당) |
|---|---|---|
| `true` (기본) | 영역마다 스크립트 하나로 `cmd` 항목을 읽는다 | facts 4번 + 영역 6번 |
| `false` | `cmd` 항목마다 따로 읽는다 | facts 4번 + `cmd` 항목 수 (약 110번) |

노드 수가 많으면 동시에 처리하는 노드 수(`--forks`, AWX 에서는 Job Template 의 Forks)를 올린다. 기본값 5 로는 한 번에 5대씩만 돈다.

접속이 안 된 노드는 보고서에 "결과 없음" 으로 남고 FAIL 로 센다.

## 7. AWX 에 얹기

| AWX | 연결하는 것 |
|---|---|
| Project | 이 저장소 |
| Inventory | Source 를 Project 로 두고 `inventory.ini` |
| Credential | SSH 키. 저장소에는 넣지 않는다 |
| Job Template "사전 점검" | `precheck.yml`. Survey 로 `precheck_only`, `precheck_fail_on_fail` 을 받는다. Job Tags 로 영역을 고른다 |
| Job Template "준비" | `prepare.yml`. 패키지를 까는 일이라 실행 권한을 따로 둔다 |
| Job Template "적용" | `remediate.yml`. 실행 권한을 따로 둔다 |
| Workflow | 준비 → 점검 → 승인 → 적용 → 점검 |
| Schedule | 점검만 주기로 |

- 플레이북과 `roles/`, `filter_plugins/` 가 같은 디렉터리에 있어야 Ansible 이 찾는다. 그래서 플레이북을 `playbooks/` 아래에 두지 않았다. AWX 에 붙일 때는 이 디렉터리를 저장소의 맨 위로 삼는 편이 간단하다.
- AWX 의 실행 환경은 컨테이너라 `out/` 에 쓴 파일은 job 이 끝나면 사라진다. 그래서 두 가지를 같이 남긴다.
  - `set_stats`: job 결과(Artifacts)에 FAIL 수와 FAIL 목록이 붙는다.
  - `precheck_summary` fact: Job Template 에서 fact 저장을 켜면 호스트 화면에서 노드별 값이 보인다.
- CSV 파일 자체를 보관하려면 `precheck_out_dir` 을 실행 환경에 붙인 볼륨으로 돌리거나, 보고 role 뒤에 올리는 단계를 더한다. 이 부분은 아직 없다.

## 8. 확인한 범위

- 확인한 것은 구조다: 읽기, 판정, 노드 간 비교, 파일 세 개 쓰기, 영역·항목·노드 고르기, 두 가지 읽는 방식.
- Rocky Linux 10.3 가상 머신 한 대를 두 노드인 것처럼 넣어 돌렸다. 노드당 항목 157개 (facts 46, 명령 111. 명령 중 36개는 sysctl 값), 두 노드에 28초가 걸렸다.
- 항목 하나하나의 명령이 실제 장비에서 맞는 값을 내는지는 전부 확인하지 않았다. 항목은 채워 나가는 대상이다.
- 그 VM 에 없는 장치와 도구에 기대는 항목은 값을 보지 못했다. 명령은 문서와 알려진 출력 형식을 보고 썼고 실제 장비에서 고쳐야 할 수 있다.

| 못 본 것 | 이유 |
|---|---|
| `base.ip_mgmt`, `base.psu_redundancy`, `base.sensors_bad`, `base.bmc_fw`, `base.bmc_reach` | BMC 가 없다 (`ipmitool`) |
| `disk.nvme.*` | NVMe 가 없다 |
| `disk.raid_fw`, `disk.hba_model`, `net.nic_model` | RAID 카드가 없다, `lspci` 가 없다 |
| `net.bonds`, `net.*.members`, `net.bond_*`, `net.lacp_*` | bond 가 없다 |
| `net.queues`, `net.ring`, `net.nic_fw` | `ethtool` 이 없다 |
| `net.switch_port` | `lldpd` 가 없다 |
| `net.vlan`, `mem.errors`, `mem.dimm`, `cpu.governor`, `cpu.tuned` | 해당 장치나 도구가 없다 |

- 아직 없는 것: BMC 를 노드 밖에서(Redfish) 읽는 role, 하드웨어 RAID 구성(제조사 도구마다 다르다), 스위치 쪽 LACP 상태, 커널 인자나 tuned 같은 나머지 설정의 적용 role.
- `disk.raid.*` (하드웨어 RAID 뒤의 드라이브: 가상 디스크, 물리 드라이브, 상태)는 실제 컨트롤러에서 돌려 보지 않았다. storcli 의 JSON 출력 모양을 기억에 기대어 쓴 견본으로만 파싱을 확인했다. 실제 출력과 키 이름이 다르면 값이 비어 NA 가 된다.
- 디스크가 RAID 컨트롤러 뒤에 있으면 `disk.nvme.*` 는 읽지 못하고 그 이유를 NA 로 낸다. NVMe 고유 값(수명 %, 예비 공간, 기록량)은 storcli 로는 나오지 않아 아직 비어 있다.
- AWX 에서는 돌려 보지 않았다. 7절은 설계다.
- `prepare.yml` 은 `--check` 로만 돌렸다. 실제로 깔아 보지는 않았다. `lldpd` 를 켜는 갈래와 `precheck_tools_extra` 는 돌려 보지 않았다.
- `remediate.yml` 은 `--check --diff` 로만 돌렸다. 실제로 값을 넣어 보지는 않았다. check 모드에서 `modprobe` 는 커널에 없는 모듈을 만나면 실패로 끝난다 (없는 것을 알려 주는 것이라 그대로 둔다).
