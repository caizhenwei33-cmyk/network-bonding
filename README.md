# Linux NIC Bonding / Link Aggregation Tutorial
# Linux 网卡绑定与链路聚合教程

> **A comprehensive guide to Linux NIC Bonding (Network Interface Bonding / Link Aggregation / NIC Teaming) —原理、部署、配置与排错**
>
> 全面讲解 Linux 网卡绑定（链路聚合）的原理、多种模式对比、原生部署与 Docker 部署、常用命令和常见问题

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 目录 | Table of Contents

- [📖 目录 | Table of Contents](#-目录--table-of-contents)
- [📌 概述 | Overview](#-概述--overview)
- [🔬 原理讲解 | How It Works](#-原理讲解--how-it-works)
- [📊 绑定模式对比 | Bonding Modes Comparison](#-绑定模式对比--bonding-modes-comparison)
- [⚙️ 前提条件 | Prerequisites](#️-前提条件--prerequisites)
- [🐧 原生部署（手动配置）| Native Deployment (Manual Configuration)](#-原生部署手动配置-native-deployment-manual-configuration)
  - [方法一：使用 ifenslave（传统方式）](#方法一使用-ifenslave传统方式)
  - [方法二：使用 nmcli（NetworkManager 方式）](#方法二使用-nmclinetworkmanager-方式)
  - [方法三：使用 netplan（Ubuntu 推荐）](#方法三使用-netplanubuntu-推荐)
- [🐳 Docker 部署 | Docker Deployment](#-docker-部署--docker-deployment)
- [📋 常用命令 | Common Commands](#-常用命令--common-commands)
- [📊 监控与调试 | Monitoring & Debugging](#-监控与调试--monitoring--debugging)
- [❓ 常见问题 | FAQ](#-常见问题--faq)
- [📚 参考资料 | References](#-参考资料--references)

---

## 📌 概述 | Overview

### 中文

**网卡绑定（NIC Bonding）** 也称为链路聚合（Link Aggregation）或网卡组合（NIC Teaming），是一种将多个物理网络接口组合成一个单一逻辑接口的技术。主要目的有两个：

1. **提高带宽** — 将多个网卡的带宽聚合，理论上 2×1Gbps 可以达到接近 2Gbps 的吞吐量
2. **提供冗余** — 当某个物理网卡或链路出现故障时，流量自动切换到其他健康网卡，实现高可用

Linux 内核从 2.4 版本开始就内置了 bonding 驱动，是一个非常成熟且广泛使用的技术。

### English

**NIC Bonding** (also known as Link Aggregation or NIC Teaming) is a technology that combines multiple physical network interfaces into a single logical interface. It serves two main purposes:

1. **Increased Bandwidth** — Aggregate bandwidth across multiple NICs; theoretically 2×1Gbps can achieve nearly 2Gbps throughput
2. **Redundancy / Failover** — If a physical NIC or link fails, traffic automatically fails over to other healthy NICs, providing high availability

The Linux kernel has included the bonding driver since version 2.4, making it a mature and widely deployed technology.

---

## 🔬 原理讲解 | How It Works

### 中文

#### 内核 bonding 驱动

Linux bonding 通过内核模块 `bonding.ko` 实现。该模块在软件层面创建一个虚拟的 bond 接口，然后将多个物理网卡（slave/成员接口）绑定到这个 bond 接口上。

数据流如下：

```
应用程序 → bond0 (虚拟接口) → 负载均衡算法 → eth0 / eth1 / eth2 (物理接口) → 物理网络
```

#### 关键概念

| 概念 | 说明 |
|------|------|
| **Master / Bond Interface** | 虚拟的上层逻辑接口（如 bond0），对外呈现为一个网卡 |
| **Slave / Member Interface** | 被绑定到 bond 的物理网卡（如 eth0, enp3s0） |
| **Aggregator** | 主动协商链路聚合的实体（802.3ad 模式下使用 LACP） |
| **Actor / Partner** | LACP 协商中的两端（本端为 Actor，对端交换机为 Partner） |

#### 数据包分发策略

不同的 bonding 模式决定了数据包如何在成员网卡之间分发：

- **基于哈希**：根据 MAC/IP/端口等字段计算哈希值，将流量映射到特定成员网卡
- **基于轮询**：依次将数据包发送到不同的成员网卡
- **主备模式**：仅使用一个活跃网卡，其他网卡作为备用

### English

#### Kernel Bonding Driver

Linux bonding is implemented via the kernel module `bonding.ko`. It creates a virtual bond interface in software, then binds multiple physical NICs (slaves/member interfaces) to it.

Data flow:

```
Application → bond0 (virtual interface) → load-balancing algorithm → eth0 / eth1 / eth2 (physical NICs) → physical network
```

#### Key Concepts

| Concept | Description |
|---------|-------------|
| **Master / Bond Interface** | Virtual logical interface (e.g., bond0) presented as a single NIC |
| **Slave / Member Interface** | Physical NICs bound to the bond (e.g., eth0, enp3s0) |
| **Aggregator** | Entity that actively negotiates link aggregation (used in 802.3ad mode via LACP) |
| **Actor / Partner** | The two ends of LACP negotiation (local=actor, switch=partner) |

#### Packet Distribution Strategies

Different bonding modes determine how packets are distributed across member NICs:

- **Hash-based**: Calculate a hash from MAC/IP/port fields to map traffic to a specific member
- **Round-robin**: Send packets sequentially across different members
- **Active-backup**: Use only one active NIC; others serve as standby

---

## 📊 绑定模式对比 | Bonding Modes Comparison

Linux bonding 支持 7 种模式（编号 0-6）：

| Mode | Name | 中文名 | Has Aggregator? | Needs Switch? | Load Balancing | Failover |
|------|------|--------|----------------|---------------|----------------|----------|
| 0 | balance-rr | 轮询策略 | No | Any | ✅ Round-robin | ✅ |
| 1 | active-backup | 主备模式 | No | Any | ❌ (one active) | ✅ |
| 2 | balance-xor | XOR 哈希策略 | No | Any | ✅ XOR hash | ✅ |
| 3 | broadcast | 广播策略 | No | Any | ❌ (broadcast all) | ✅ |
| 4 | 802.3ad | IEEE 802.3ad 动态聚合 | Yes (LACP) | LACP-capable | ✅ XOR/TLB hash | ✅ |
| 5 | balance-tlb | 自适应传输负载均衡 | No | Any | ✅ (outbound only) | ✅ |
| 6 | balance-alb | 自适应负载均衡 | No | Any | ✅ (inbound+outbound) | ✅ |

### 模式详解

| Mode | 中文名称 | 描述 | 适用场景 |
|------|----------|------|----------|
| 0 | 轮询 | 数据包按顺序从每个 slave 发送，从第一个到最后循环 | 需要最大吞吐量且不要求会话保持 |
| 1 | 主备 | 只有一个 slave 活跃，故障时切换到备用 slave | 仅需冗余的场景（最常见） |
| 2 | XOR | 基于源 MAC 和目的 MAC 的 XOR 值选择 slave | 简单负载均衡 |
| 3 | 广播 | 所有数据包从所有 slave 发送 | 特定高可靠场景（罕见） |
| 4 | 802.3ad | 使用 LACP 协议与交换机协商聚合组，支持 IEEE 802.3ad 标准 | 企业级链路聚合（需要交换机支持） |
| 5 | TLB | 出站流量基于负载分布，入站流量只由当前 slave 接收 | 出站流量大的场景 |
| 6 | ALB | 出站 TLB + 入站 ARP 协商负载均衡 | 双向流量大的场景（最灵活） |

> **💡 推荐**：对于大多数服务器场景，推荐 mode=4 (802.3ad) 配合 LACP 交换机，或 mode=1 (active-backup) 用于简单的冗余需求。

### English: Modes Comparison

| Mode | Name | Description | Use Case |
|------|------|-------------|----------|
| 0 | balance-rr | Packets transmitted round-robin from first to last slave | Maximum throughput, no session persistence needed |
| 1 | active-backup | Only one slave active; fails over to standby | Redundancy only (most common for simplicity) |
| 2 | balance-xor | Transmit based on XOR of source/dest MAC | Simple load balancing |
| 3 | broadcast | All packets transmitted on all slaves | Special high-reliability scenarios (rare) |
| 4 | 802.3ad | IEEE 802.3ad dynamic link aggregation via LACP | Enterprise link aggregation (switch required) |
| 5 | balance-tlb | Outbound load balancing; inbound handled by current slave | Heavy outbound traffic |
| 6 | balance-alb | TLB + inbound ARP negotiation for both directions | Heavy bidirectional traffic (most flexible) |

> **💡 Recommendation**: For most server scenarios, use mode=4 (802.3ad) with LACP-capable switches, or mode=1 (active-backup) for simple redundancy.

---

## ⚙️ 前提条件 | Prerequisites

### 中文

- Linux 操作系统（本文基于 Ubuntu 22.04 / CentOS Stream 9）
- 至少 2 个物理网卡（或虚拟机中的虚拟网卡）
- root 或 sudo 权限
- bonding 内核模块已加载
- （可选）支持 LACP 的交换机（用于 mode 4）

### English

- Linux OS (this guide uses Ubuntu 22.04 / CentOS Stream 9)
- At least 2 physical NICs (or virtual NICs in a VM)
- root or sudo access
- bonding kernel module loaded
- (Optional) LACP-capable switch (for mode 4)

---

## 🐧 原生部署（手动配置）| Native Deployment (Manual Configuration)

### 方法一：使用 ifenslave（传统方式）

#### 中文

ifenslave 是 Linux 上配置 bonding 的传统工具。以下步骤在 Ubuntu/Debian 系统上演示 mode=1 (active-backup) 和 mode=4 (802.3ad)。

**1. 安装 ifenslave**

```bash
# Debian/Ubuntu
apt update && apt install -y ifenslave

# CentOS/RHEL/Fedora (通常已内置)
yum install -y ifenslave
```

**2. 加载 bonding 内核模块**

```bash
modprobe bonding
echo "bonding" >> /etc/modules
```

**3. 创建 bond 接口配置文件**

```bash
# 确保 ifenslave 已加载
lsmod | grep bonding
```

**Ubuntu/Debian — /etc/network/interfaces 配置示例：**

**Mode 1 — Active-Backup：**

```ini
# /etc/network/interfaces
auto bond0
iface bond0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
    bond-slaves eth0 eth1
    bond-mode 1
    bond-miimon 100
    bond-primary eth0
    bond-primary-reselect 1

auto eth0
iface eth0 inet manual
    bond-master bond0

auto eth1
iface eth1 inet manual
    bond-master bond0
```

**Mode 4 — 802.3ad (LACP)：**

```ini
# /etc/network/interfaces
auto bond0
iface bond0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
    bond-slaves eth0 eth1
    bond-mode 4
    bond-miimon 100
    bond-lacp-rate fast
    bond-xmit-hash-policy layer3+4

auto eth0
iface eth0 inet manual
    bond-master bond0

auto eth1
iface eth1 inet manual
    bond-master bond0
```

**4. 重启网络服务或接口**

```bash
# 重启网络
systemctl restart networking
# 或手工启停
ifdown bond0 && ifup bond0
```

### English: Method 1 — Using ifenslave

**1. Install ifenslave**

```bash
# Debian/Ubuntu
apt update && apt install -y ifenslave

# CentOS/RHEL/Fedora (usually built-in)
yum install -y ifenslave
```

**2. Load bonding kernel module**

```bash
modprobe bonding
echo "bonding" >> /etc/modules
```

**3. Configure bond interface**

**Ubuntu/Debian — /etc/network/interfaces:**

**Mode 1 — Active-Backup:**

```ini
auto bond0
iface bond0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
    bond-slaves eth0 eth1
    bond-mode 1
    bond-miimon 100
    bond-primary eth0
    bond-primary-reselect 1

auto eth0
iface eth0 inet manual
    bond-master bond0

auto eth1
iface eth1 inet manual
    bond-master bond0
```

**Mode 4 — 802.3ad (LACP):**

```ini
auto bond0
iface bond0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 1.1.1.1
    bond-slaves eth0 eth1
    bond-mode 4
    bond-miimon 100
    bond-lacp-rate fast
    bond-xmit-hash-policy layer3+4

auto eth0
iface eth0 inet manual
    bond-master bond0

auto eth1
iface eth1 inet manual
    bond-master bond0
```

**4. Restart networking**

```bash
systemctl restart networking
# or manually
ifdown bond0 && ifup bond0
```

---

### 方法二：使用 nmcli（NetworkManager 方式）

#### 中文

对于使用 NetworkManager 的系统（如 CentOS/RHEL 8+、Fedora、Ubuntu 桌面版），推荐使用 `nmcli`：

```bash
# 创建 bond 接口 (mode=1 active-backup)
nmcli connection add type bond con-name bond0 ifname bond0 mode active-backup
nmcli connection add type ethernet con-name bond0-eth0 ifname eth0 master bond0
nmcli connection add type ethernet con-name bond0-eth1 ifname eth1 master bond0

# 配置 IP 地址
nmcli connection modify bond0 ipv4.addresses 192.168.1.100/24
nmcli connection modify bond0 ipv4.gateway 192.168.1.1
nmcli connection modify bond0 ipv4.dns "8.8.8.8 1.1.1.1"
nmcli connection modify bond0 ipv4.method manual

# 启动
nmcli connection up bond0
nmcli connection up bond0-eth0
nmcli connection up bond0-eth1
```

**Mode 4 (802.3ad) 版本：**

```bash
# 创建 bond 接口 (mode=4 802.3ad)
nmcli connection add type bond con-name bond0 ifname bond0 mode 802.3ad
nmcli connection add type ethernet con-name bond0-eth0 ifname eth0 master bond0
nmcli connection add type ethernet con-name bond0-eth1 ifname eth1 master bond0

# 配置 LACP 速率
nmcli connection modify bond0 bond.options "mode=802.3ad,miimon=100,lacp_rate=fast,xmit_hash_policy=layer3+4"

# 配置 IP
nmcli connection modify bond0 ipv4.addresses 192.168.1.100/24
nmcli connection modify bond0 ipv4.gateway 192.168.1.1
nmcli connection modify bond0 ipv4.dns "8.8.8.8 1.1.1.1"
nmcli connection modify bond0 ipv4.method manual

# 启动
nmcli connection up bond0
nmcli connection up bond0-eth0
nmcli connection up bond0-eth1
```

### English: Method 2 — Using nmcli (NetworkManager)

For systems using NetworkManager (CentOS/RHEL 8+, Fedora, Ubuntu Desktop):

```bash
# Create bond interface (mode=1 active-backup)
nmcli connection add type bond con-name bond0 ifname bond0 mode active-backup
nmcli connection add type ethernet con-name bond0-eth0 ifname eth0 master bond0
nmcli connection add type ethernet con-name bond0-eth1 ifname eth1 master bond0

# Configure IP
nmcli connection modify bond0 ipv4.addresses 192.168.1.100/24
nmcli connection modify bond0 ipv4.gateway 192.168.1.1
nmcli connection modify bond0 ipv4.dns "8.8.8.8 1.1.1.1"
nmcli connection modify bond0 ipv4.method manual

# Bring up
nmcli connection up bond0
nmcli connection up bond0-eth0
nmcli connection up bond0-eth1
```

**Mode 4 (802.3ad) version:**

```bash
nmcli connection add type bond con-name bond0 ifname bond0 mode 802.3ad
nmcli connection add type ethernet con-name bond0-eth0 ifname eth0 master bond0
nmcli connection add type ethernet con-name bond0-eth1 ifname eth1 master bond0
nmcli connection modify bond0 bond.options "mode=802.3ad,miimon=100,lacp_rate=fast,xmit_hash_policy=layer3+4"
nmcli connection modify bond0 ipv4.addresses 192.168.1.100/24
nmcli connection modify bond0 ipv4.gateway 192.168.1.1
nmcli connection modify bond0 ipv4.dns "8.8.8.8 1.1.1.1"
nmcli connection modify bond0 ipv4.method manual
nmcli connection up bond0
nmcli connection up bond0-eth0
nmcli connection up bond0-eth1
```

---

### 方法三：使用 netplan（Ubuntu 推荐）

#### 中文

Ubuntu 18.04+ 使用 netplan 作为默认网络配置工具。以下 YAML 配置文件位于 `/etc/netplan/` 目录。

**Mode 4 — 802.3ad 示例：**

```yaml
# /etc/netplan/01-bonding.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
    eth1:
      dhcp4: no
  bonds:
    bond0:
      interfaces: [eth0, eth1]
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
      parameters:
        mode: 802.3ad
        mii-monitor-interval: 100
        lacp-rate: fast
        transmit-hash-policy: layer3+4
```

**Mode 1 — Active-Backup 示例：**

```yaml
# /etc/netplan/01-bonding-active-backup.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
    eth1:
      dhcp4: no
  bonds:
    bond0:
      interfaces: [eth0, eth1]
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
      parameters:
        mode: active-backup
        mii-monitor-interval: 100
        primary: eth0
```

**应用配置：**

```bash
netplan apply
```

### English: Method 3 — Using netplan (Ubuntu 18.04+)

**Mode 4 — 802.3ad example:**

```yaml
# /etc/netplan/01-bonding.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
    eth1:
      dhcp4: no
  bonds:
    bond0:
      interfaces: [eth0, eth1]
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
      parameters:
        mode: 802.3ad
        mii-monitor-interval: 100
        lacp-rate: fast
        transmit-hash-policy: layer3+4
```

**Mode 1 — Active-Backup example:**

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
    eth1:
      dhcp4: no
  bonds:
    bond0:
      interfaces: [eth0, eth1]
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
      parameters:
        mode: active-backup
        mii-monitor-interval: 100
        primary: eth0
```

**Apply configuration:**

```bash
netplan apply
```

---

## 🐳 Docker 部署 | Docker Deployment

### 中文

在 Docker 容器内使用 bonding 通常不推荐（容器应该依赖宿主机的网络配置），但有些场景下（如网络命名空间隔离、Macvlan/Ipvlan 网络）你可能需要在宿主机配置 bonding 后传递给 Docker 容器。

#### 方案一：宿主机配置 bonding + Docker 使用 host 网络

这是最推荐的方案。

```bash
# 1. 在宿主机配置 bonding（使用上述任意方法）
# 2. 在 Docker 容器中使用 host 网络
docker run --rm --network host alpine ip link show bond0

# 或使用 macvlan 驱动，将 bond 接口作为 parent
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=bond0 \
  my-macvlan-network

docker run --rm --network my-macvlan-network alpine ip addr show
```

#### 方案二：在容器内创建 bonding（不推荐生产环境）

```dockerfile
# Dockerfile
FROM ubuntu:22.04
RUN apt update && apt install -y ifenslave iproute2 iputils-ping net-tools \
    && rm -rf /var/lib/apt/lists/*
# 容器内使用 bonding 需要特权模式和内核模块
```

运行：
```bash
# 需要 --privileged 和 --cap-add=NET_ADMIN
docker run --rm -it --privileged --cap-add=NET_ADMIN bonding-demo bash
# 容器内：
# modprobe bonding
# ip link add bond0 type bond mode active-backup
# ip link set eth0 master bond0
# ip link set eth1 master bond0
```

### English: Docker Deployment

Using bonding inside a Docker container is generally not recommended (containers should rely on the host's network configuration). However, in some cases (network namespace isolation, Macvlan/Ipvlan networks) you may need bonding on the host passed to containers.

#### Option 1: Host bonding + Docker host/macvlan network (RECOMMENDED)

```bash
# 1. Configure bonding on the host (use any method above)
# 2. Use host network in Docker
docker run --rm --network host alpine ip link show bond0

# Or use macvlan with bond interface as parent
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=bond0 \
  my-macvlan-network

docker run --rm --network my-macvlan-network alpine ip addr show
```

#### Option 2: Bonding inside container (NOT recommended for production)

```dockerfile
# Dockerfile
FROM ubuntu:22.04
RUN apt update && apt install -y ifenslave iproute2 iputils-ping net-tools \
    && rm -rf /var/lib/apt/lists/*
```

Run:
```bash
docker run --rm -it --privileged --cap-add=NET_ADMIN bonding-demo bash
# Inside container:
# modprobe bonding
# ip link add bond0 type bond mode active-backup
# ip link set eth0 master bond0
# ip link set eth1 master bond0
```

---

## 📋 常用命令 | Common Commands

### 中文

以下是管理和排查 bonding 的常用命令：

| 命令 | 说明 |
|------|------|
| `cat /proc/net/bonding/bond0` | 查看 bond0 的详细状态 |
| `lsmod \| grep bonding` | 检查 bonding 内核模块是否加载 |
| `ip link show bond0` | 显示 bond0 接口信息 |
| `ip -s link show bond0` | 显示 bond0 接口统计信息 |
| `ip link set bond0 down/up` | 启用/禁用 bond0 |
| `ip link set eth0 nomaster` | 从 bond 中移除 eth0 |
| `systemctl restart networking` | 重启网络服务 |
| `netplan apply` | 应用 netplan 配置 |
| `nmcli connection show` | 查看 NetworkManager 连接 |
| `nmcli device status` | 查看网络设备状态 |
| `ethtool bond0` | 查看 bond0 的 ethtool 信息 |
| `ethtool -S bond0` | 查看 bond0 的详细统计 |
| `echo "+eth1" > /sys/class/net/bond0/bonding/slaves` | 动态添加成员（不重启网络） |
| `echo "-eth1" > /sys/class/net/bond0/bonding/slaves` | 动态移除成员 |
| `echo 1 > /sys/class/net/bond0/bonding/mode` | 动态更改模式 |
| `ping -f -c 1000 192.168.1.1` | 测试 bonding 的稳定性和丢包率 |

### English: Common Commands

| Command | Description |
|---------|-------------|
| `cat /proc/net/bonding/bond0` | View detailed bonding status |
| `lsmod \| grep bonding` | Check if bonding kernel module is loaded |
| `ip link show bond0` | Show bond0 interface info |
| `ip -s link show bond0` | Show bond0 interface statistics |
| `ip link set bond0 down/up` | Enable/disable bond0 |
| `ip link set eth0 nomaster` | Remove eth0 from bond |
| `systemctl restart networking` | Restart network service |
| `netplan apply` | Apply netplan configuration |
| `nmcli connection show` | List NetworkManager connections |
| `nmcli device status` | Show network device status |
| `ethtool bond0` | Show ethtool info for bond0 |
| `ethtool -S bond0` | Show detailed bond0 statistics |
| `echo "+eth1" > /sys/class/net/bond0/bonding/slaves` | Dynamically add a member |
| `echo "-eth1" > /sys/class/net/bond0/bonding/slaves` | Dynamically remove a member |
| `echo 1 > /sys/class/net/bond0/bonding/mode` | Change mode dynamically |
| `ping -f -c 1000 192.168.1.1` | Test bonding stability and packet loss |

---

## 📊 监控与调试 | Monitoring & Debugging

### 中文

#### 1. 查看 bond 状态

```bash
cat /proc/net/bonding/bond0
```

输出示例（Active-Backup 模式）：

```
Ethernet Channel Bonding Driver: v5.15.0-91-generic
Bonding Mode: fault-tolerance (active-backup)
Primary Slave: eth0 (primary_reselect always)
Currently Active Slave: eth0
MII Status: up
MII Polling Interval (ms): 100
Up Delay (ms): 0
Down Delay (ms): 0
Peer Notification Delay (ms): 0

Slave Interface: eth0
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: aa:bb:cc:dd:ee:01

Slave Interface: eth1
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: aa:bb:cc:dd:ee:02
```

#### 2. 802.3ad (LACP) 状态

```bash
cat /proc/net/bonding/bond0 | grep -A5 "LACP"
```

会显示 LACP 协商状态，包括 Actor 和 Partner 的系统优先级、Key 和状态标志。

#### 3. 模拟链路故障测试

```bash
# 断开一个 slave
ip link set eth0 down
# 然后查看 bond 状态，验证自动切换
cat /proc/net/bonding/bond0 | grep "Currently Active Slave"

# 恢复
ip link set eth0 up
```

#### 4. 性能测试

```bash
# 安装 iperf3
apt install -y iperf3

# 服务端（bond0 的 IP）
iperf3 -s -B 192.168.1.100

# 客户端
iperf3 -c 192.168.1.100 -P 4 -t 30
```

### English: Monitoring & Debugging

#### 1. Check bond status

```bash
cat /proc/net/bonding/bond0
```

Sample output (Active-Backup mode):

```
Ethernet Channel Bonding Driver: v5.15.0-91-generic
Bonding Mode: fault-tolerance (active-backup)
Primary Slave: eth0 (primary_reselect always)
Currently Active Slave: eth0
MII Status: up
...
```

#### 2. LACP status (mode 4)

```bash
cat /proc/net/bonding/bond0 | grep -A5 "LACP"
```

#### 3. Test failover

```bash
# Take down a slave
ip link set eth0 down
# Verify automatic failover
cat /proc/net/bonding/bond0 | grep "Currently Active Slave"

# Restore
ip link set eth0 up
```

#### 4. Performance testing

```bash
apt install -y iperf3

# Server (bond0 IP)
iperf3 -s -B 192.168.1.100

# Client
iperf3 -c 192.168.1.100 -P 4 -t 30
```

---

## ❓ 常见问题 | FAQ

### Q1: bonding 不工作，bond0 无法 ping 通

**中文：**
- 检查 `cat /proc/net/bonding/bond0` 确保 MII Status 为 up
- 检查防火墙规则是否阻止流量
- 确认所有 slave 网卡处于 up 状态：`ip link show eth0 eth1`
- 检查交换机端口配置，mode 4 需要交换机启用 LACP

**English:**
- Check `cat /proc/net/bonding/bond0` to verify MII Status is up
- Check firewall rules
- Verify all slave interfaces are up: `ip link show eth0 eth1`
- For mode 4, ensure the switch has LACP enabled

### Q2: 为什么实际带宽没有达到 N×1Gbps？

**中文：**
Bonding 的带宽聚合依赖于负载均衡模式和数据流特性：
- 单个 TCP 连接通常只能使用一个 slave 的带宽（取决于哈希策略）
- 需要有多个并发连接才能利用聚合带宽
- 检查 `xmit_hash_policy`，`layer3+4` 比 `layer2` 有更好的分发效果

**English:**
Bonding bandwidth aggregation depends on the balancing mode and traffic pattern:
- A single TCP connection typically uses only one slave's bandwidth (depends on hash policy)
- Multiple concurrent connections are needed to utilize aggregate bandwidth
- Use `xmit_hash_policy=layer3+4` for better distribution than `layer2`

### Q3: 热插拔时 bonding 不自动恢复

**中文：**
- 确认 `miimon` 已设置（如 `miimon=100`）
- 检查链路故障计数：`cat /proc/net/bonding/bond0 | grep "Link Failure Count"`
- 考虑增加 `updelay` 参数防止链路抖动导致的频繁切换

**English:**
- Ensure `miimon` is set (e.g., `miimon=100`)
- Check link failure count: `cat /proc/net/bonding/bond0 | grep "Link Failure Count"`
- Consider adding `updelay` to prevent flapping

### Q4: 如何判断当前活跃的 slave？

**中文：**
```bash
cat /proc/net/bonding/bond0 | grep "Currently Active Slave"
```
对于 mode 1，会显示当前活跃的 slave；
对于 mode 0/2/4，所有 slave 都可能在使用，没有唯一活跃 slave。

**English:**
```bash
cat /proc/net/bonding/bond0 | grep "Currently Active Slave"
```
For mode 1, this shows the current active slave;
For modes 0/2/4, all slaves may be in use, no single active slave.

### Q5: 交换机需要什么配置？

**中文：**
- **Mode 0,1,2,3,5,6**：普通交换机即可，不需要特殊配置
- **Mode 4 (802.3ad)**：交换机必须支持 LACP（IEEE 802.3ad/802.1AX），并配置对应的 LAG/LACP 端口组
  - Cisco: `channel-group 1 mode active`
  - Huawei: `eth-trunk 1 mode lacp-static`
  - H3C: `link-aggregation mode dynamic`

**English:**
- **Modes 0,1,2,3,5,6**: Standard switch, no special configuration needed
- **Mode 4 (802.3ad)**: Switch must support LACP (IEEE 802.3ad/802.1AX) with corresponding LAG/LACP port group
  - Cisco: `channel-group 1 mode active`
  - Huawei: `eth-trunk 1 mode lacp-static`
  - H3C: `link-aggregation mode dynamic`

### Q6: 虚拟机中使用 bonding 需要注意什么？

**中文：**
- 确保虚拟网卡支持 MAC 地址更改（VMware 需要设置 `macAddressChangeOK=true` 或桥接模式）
- 某些虚拟化平台默认会过滤其他 MAC 地址的流量，KVM/VMware 需要开启混杂模式或在虚拟交换机上启用 MAC 欺骗
- 对于 mode 1 (active-backup)，MAC 地址问题较少

**English:**
- Ensure virtual NICs support MAC address changes (VMware may need `macAddressChangeOK=true` or bridged mode)
- Some hypervisors filter traffic from non-default MAC addresses; enable promiscuous mode or MAC spoofing
- Mode 1 (active-backup) has fewer MAC-related issues

### Q7: bonding 和 teaming 有什么区别？

**中文：**
- **Bonding**：Linux 内核原生，通过 `bonding.ko` 模块实现，轻量级且广泛使用
- **Teaming**：较新的实现，通过 `libteam` 库提供更灵活的驱动架构，支持 JSON 配置、LACP 更完善的实现等
- 对于大多数场景，bonding 仍然是最常用和最可靠的选择

**English:**
- **Bonding**: Native Linux kernel implementation via `bonding.ko`, lightweight and widely used
- **Teaming**: Newer implementation via `libteam` library with more flexible driver architecture, JSON config, better LACP support
- For most scenarios, bonding remains the most common and reliable choice

---

## 📚 参考资料 | References

- [Linux Kernel Bonding Documentation](https://www.kernel.org/doc/Documentation/networking/bonding.rst)
- [Red Hat Enterprise Linux — Configuring Network Bonding](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/configuring-network-bonding_configuring-and-managing-networking)
- [Ubuntu Netplan — Bonding](https://netplan.readthedocs.io/en/stable/netplan-yaml/#bond-parameters)
- [IEEE 802.3ad Link Aggregation](https://en.wikipedia.org/wiki/Link_aggregation)

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**

```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
