# POC 1: VXLAN-based UDN Cross-Cluster Connectivity

## Architecture Overview

This POC establishes cross-cluster connectivity for OpenShift User Defined Networks (UDN) using VXLAN tunnels with routing table segregation.

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    CLUSTER 1                                                 │
│                              UDN CIDR: 172.50.0.0/16                                         │
│                           Allocated Subnet: 172.50.4.0/24                                    │
│                                                                                              │
│  ┌────────────────┐                                                                          │
│  │  Pod (blue-ns) │                                                                          │
│  │  172.50.4.4    │                                                                          │
│  └───────┬────────┘                                                                          │
│          │                                                                                   │
│          ▼                                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐                            │
│  │          OVN Blue Logical Router                            │                            │
│  │                                                             │                            │
│  │  Router Policy: ip4.dst == 192.168.0.0/16                  │                            │
│  │                 → reroute 172.50.4.2 (ovn-k8s-mp1)         │                            │
│  │                                                             │                            │
│  │  SNAT Rule: 172.50.4.0/24 → 169.254.0.22                   │                            │
│  │             exempted_ext_ips: [192.168.0.0/16]             │                            │
│  └──────────────────────┬──────────────────────────────────────┘                            │
│                         │                                                                   │
│                         ▼                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐                            │
│  │          Gateway Node (Submariner Gateway)                  │                            │
│  │          Public IP: X.X.X.X                             │                            │
│  │                                                             │                            │
│  │  ┌───────────────────────────────────────────────────────┐ │                            │
│  │  │  Host Routing Namespace                               │ │                            │
│  │  │                                                        │ │                            │
│  │  │  IP Rules (iif blue):                                 │ │                            │
│  │  │   - from 172.50.0.0/16 → table 149                    │ │                            │
│  │  │   - from 192.168.0.0/16 → table 150                   │ │                            │
│  │  │                                                        │ │                            │
│  │  │  Table 149: 192.168.0.0/16 via 172.50.4.2 dev ovn-k8s-mp1  │ │                        │
│  │  │  Table 150: 172.50.0.0/16 via 172.50.4.2 dev ovn-k8s-mp1  │ │                        │
│  │  │                                                        │ │                            │
│  │  │  ┌──────────────────────────────────────────────────┐ │ │                            │
│  │  │  │  VRF "blue" (table 1016)                         │ │ │                            │
│  │  │  │                                                  │ │ │                            │
│  │  │  │  ovn-k8s-mp1: 172.50.4.2/24                      │ │ │                            │
│  │  │  │  vxlan-blue: 10.255.1.1/30                       │ │ │                            │
│  │  │  │  VNI: 100, Port: 4800                            │ │ │                            │
│  │  │  │  FDB: 00:00:00:00:00:00 → Y.Y.Y.Y            │ │ │                            │
│  │  │  │                                                  │ │ │                            │
│  │  │  │  VRF Routes:                                     │ │ │                            │
│  │  │  │   - 192.168.0.0/16 via 10.255.1.2 dev vxlan-blue │ │ │                            │
│  │  │  │   - 172.50.0.0/16 dev ovn-k8s-mp1 (local)        │ │ │                            │
│  │  │  └──────────────────┬───────────────────────────────┘ │ │                            │
│  │  └─────────────────────┼───────────────────────────────┘ │                            │
│  │                        │                                 │                            │
│  │                        ▼                                 │                            │
│  │                   br-ex (bridge)                         │                            │
│  └────────────────────────┬──────────────────────────────────┘                            │
│                             │                                                               │
└─────────────────────────────┼───────────────────────────────────────────────────────────────┘
                              │
                              │  VXLAN Tunnel (UDP 4800)
                              │  Outer: Cluster1-IP:4800 ↔ Cluster2-IP:4800
                              │  Inner: 172.50.0.0/16 ↔ 192.168.0.0/16
                              │
┌─────────────────────────────┼───────────────────────────────────────────────────────────────┐
│                             │                                                               │
│                             ▼                                                               │
│  ┌──────────────────────────┴──────────────────────────────────┐                            │
│  │          Gateway Node (Submariner Gateway)                  │                            │
│  │          Public IP: Y.Y.Y.Y                             │                            │
│  │                                                             │                            │
│  │  ┌───────────────────────────────────────────────────────┐ │                            │
│  │  │  Host Routing Namespace                               │ │                            │
│  │  │                                                        │ │                            │
│  │  │  IP Rules (iif blue):                                 │ │                            │
│  │  │   - from 192.168.0.0/16 → table 149                   │ │                            │
│  │  │   - from 172.50.0.0/16 → table 150                    │ │                            │
│  │  │                                                        │ │                            │
│  │  │  Table 149: 172.50.0.0/16 via 192.168.4.2 dev ovn-k8s-mp1  │ │                        │
│  │  │  Table 150: 192.168.0.0/16 via 192.168.4.2 dev ovn-k8s-mp1 │ │                        │
│  │  │                                                        │ │                            │
│  │  │  ┌──────────────────────────────────────────────────┐ │ │                            │
│  │  │  │  VRF "blue" (table 1016)                         │ │ │                            │
│  │  │  │                                                  │ │ │                            │
│  │  │  │  ovn-k8s-mp1: 192.168.4.2/24                     │ │ │                            │
│  │  │  │  vxlan-blue: 10.255.1.2/30                       │ │ │                            │
│  │  │  │  VNI: 100, Port: 4800                            │ │ │                            │
│  │  │  │  FDB: 00:00:00:00:00:00 → X.X.X.X            │ │ │                            │
│  │  │  │                                                  │ │ │                            │
│  │  │  │  VRF Routes:                                     │ │ │                            │
│  │  │  │   - 172.50.0.0/16 via 10.255.1.1 dev vxlan-blue  │ │ │                            │
│  │  │  │   - 192.168.0.0/16 dev ovn-k8s-mp1 (local)       │ │ │                            │
│  │  │  └──────────────────┬───────────────────────────────┘ │ │                            │
│  │  └─────────────────────┼───────────────────────────────┘ │                            │
│  │                        │                                 │                            │
│  │                        ▼                                 │                            │
│  │                   br-ex (bridge)                         │                            │
│  └────────────────────────┬──────────────────────────────────┘                            │
│                             │                                                               │
│                             ▼                                                               │
│  ┌─────────────────────────────────────────────────────────────┐                            │
│  │          OVN Blue Logical Router                            │                            │
│  │                                                             │                            │
│  │  Router Policy: ip4.dst == 172.50.0.0/16                   │                            │
│  │                 → reroute 192.168.4.2 (ovn-k8s-mp1)        │                            │
│  │                                                             │                            │
│  │  SNAT Rule: 192.168.4.0/24 → 169.254.0.22                  │                            │
│  │             exempted_ext_ips: [172.50.0.0/16]              │                            │
│  └──────────────────────┬──────────────────────────────────────┘                            │
│                         │                                                                   │
│                         ▼                                                                   │
│  ┌────────────────┐                                                                          │
│  │  Pod (blue-ns) │                                                                          │
│  │  192.168.4.4   │                                                                          │
│  └────────────────┘                                                                          │
│                                                                                              │
│                              UDN CIDR: 192.168.0.0/16                                        │
│                           Allocated Subnet: 192.168.4.0/24                                   │
│                                    CLUSTER 2                                                 │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Traffic Flow

**Outbound (Cluster 1 → Cluster 2):**
1. Pod → OVN Blue Router
2. Router policy matches `ip4.dst == 192.168.0.0/16` → reroute to ovn-k8s-mp interface
3. Traffic enters blue VRF via ovn-k8s-mp
4. IP rule matches `from 172.50.0.0/16 to 192.168.0.0/16` → lookup table 100
5. Table 100 routes to VXLAN tunnel: `192.168.0.0/16 via 10.255.1.2 dev vxlan-blue`
6. VXLAN encapsulation with outer headers (gateway IPs, port 4800)
7. Remote cluster receives and decapsulates

**Inbound (Cluster 2 → Cluster 1):**
1. VXLAN receives traffic from remote cluster (source 192.168.x.x, dest 172.50.x.x)
2. IP rule matches `from 192.168.0.0/16 to 172.50.0.0/16` → lookup table 150
3. Table 150 routes to OVN gateway: `172.50.0.0/16 via 172.50.4.1 dev ovn-k8s-mp1`
4. OVN routes to destination pod

### Network Details

> **Note:** The values below are examples from a specific deployment. Your actual values will vary based on your cluster configuration.

**Cluster 1:**
- Gateway: `cluster1-gcp-submariner-gw-us-east1-b-xxxxx` (example)
- Public IP: `X.X.X.X` (example)
- UDN CIDR: `172.50.0.0/16` (allocated subnet: `172.50.4.0/24`)
- VXLAN endpoint: `10.255.1.1/30`
- OVN pod: `ovnkube-node-xxxxx` (example)

**Cluster 2:**
- Gateway: `cluster2-gcp-submariner-gw-us-east1-b-xxxxx` (example)
- Public IP: `Y.Y.Y.Y` (example)
- UDN CIDR: `192.168.0.0/16` (allocated subnet: `192.168.4.0/24`)
- VXLAN endpoint: `10.255.1.2/30`
- OVN pod: `ovnkube-node-xxxxx` (example)

**VXLAN Tunnel:**
- Port: `4800` (UDP)
- VNI: `100`
- Device: `br-ex`

---

## Step-by-Step Implementation

### 1. Cloud Infrastructure Preparation

#### 1.1 Create Gateway Nodes with Submariner Prepare

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  subctl cloud prepare gcp --ocp-metadata /path/to/cluster1/metadata.json \
  --natt-port 4800

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  subctl cloud prepare gcp --ocp-metadata /path/to/cluster2/metadata.json \
  --natt-port 4800
```

**Wait:** 3-5 minutes for gateway nodes to come up

#### 1.2 Verify Gateway Nodes

```bash
# Check gateway node on cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get nodes --show-labels | grep submariner.io/gateway=true

# Check gateway node on cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get nodes --show-labels | grep submariner.io/gateway=true
```

Expected output (example):
- Cluster 1: `cluster1-gcp-submariner-gw-us-east1-b-xxxxx`
- Cluster 2: `cluster2-gcp-submariner-gw-us-east1-b-xxxxx`

#### 1.3 Get Gateway Public IPs

```bash
# Cluster 1
GW1_NODE=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get nodes -l submariner.io/gateway=true -o name | cut -d/ -f2)
GW1_IP=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get node $GW1_NODE -o jsonpath='{.status.addresses[?(@.type=="ExternalIP")].address}')

# Cluster 2
GW2_NODE=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get nodes -l submariner.io/gateway=true -o name | cut -d/ -f2)
GW2_IP=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get node $GW2_NODE -o jsonpath='{.status.addresses[?(@.type=="ExternalIP")].address}')

echo "Cluster 1 Gateway: $GW1_NODE → $GW1_IP"
echo "Cluster 2 Gateway: $GW2_NODE → $GW2_IP"
```

---

### 2. User Defined Network Setup

#### 2.1 Create Namespace with Label

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl create namespace blue-ns
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl label namespace blue-ns blue-network=true

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl create namespace blue-ns
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl label namespace blue-ns blue-network=true
```

#### 2.2 Create ClusterUserDefinedNetwork

**Cluster 1 (172.50.0.0/16):**
```bash
cat <<EOF | KUBECONFIG=/path/to/cluster1/auth/kubeconfig kubectl apply -f -
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: blue
spec:
  namespaceSelector:
    matchLabels:
      blue-network: "true"
  network:
    topology: Layer3
    layer3:
      role: Primary
      subnets:
      - cidr: 172.50.0.0/16
        hostSubnet: 24
EOF
```

**Cluster 2 (192.168.0.0/16):**
```bash
cat <<EOF | KUBECONFIG=/path/to/cluster2/auth/kubeconfig kubectl apply -f -
apiVersion: k8s.ovn.org/v1
kind: ClusterUserDefinedNetwork
metadata:
  name: blue
spec:
  namespaceSelector:
    matchLabels:
      blue-network: "true"
  network:
    topology: Layer3
    layer3:
      role: Primary
      subnets:
      - cidr: 192.168.0.0/16
        hostSubnet: 24
EOF
```

#### 2.3 Verify NAD Creation

```bash
# Wait for NADs
sleep 15

# Verify cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get network-attachment-definitions -n blue-ns

# Verify cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get network-attachment-definitions -n blue-ns
```

---

### 3. VXLAN Tunnel Configuration

#### 3.1 Get OVN-Kubernetes Node Pods

```bash
# Cluster 1
OVN_POD1=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get pods -n openshift-ovn-kubernetes -o wide | grep $GW1_NODE | awk '{print $1}')

# Cluster 2
OVN_POD2=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get pods -n openshift-ovn-kubernetes -o wide | grep $GW2_NODE | awk '{print $1}')

echo "Cluster 1 OVN Pod: $OVN_POD1"
echo "Cluster 2 OVN Pod: $OVN_POD2"
```

#### 3.2 Create VXLAN Tunnel on Cluster 1

```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- bash -c "
# Create VXLAN interface
ip link add vxlan-blue type vxlan id 100 dstport 4800 dev br-ex nolearning

# Add to blue VRF
ip link set vxlan-blue master blue

# Assign IP
ip addr add 10.255.1.1/30 dev vxlan-blue

# Bring up
ip link set vxlan-blue up

# Add FDB entry to remote cluster
bridge fdb append 00:00:00:00:00:00 dev vxlan-blue dst $GW2_IP

# Set rp_filter to loose mode
echo 2 > /proc/sys/net/ipv4/conf/vxlan-blue/rp_filter

# Verify
echo '=== VXLAN Interface Status ==='
ip -d link show vxlan-blue
ip addr show vxlan-blue
bridge fdb show dev vxlan-blue
"
```

#### 3.3 Create VXLAN Tunnel on Cluster 2

```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- bash -c "
# Create VXLAN interface
ip link add vxlan-blue type vxlan id 100 dstport 4800 dev br-ex nolearning

# Add to blue VRF
ip link set vxlan-blue master blue

# Assign IP
ip addr add 10.255.1.2/30 dev vxlan-blue

# Bring up
ip link set vxlan-blue up

# Add FDB entry to remote cluster
bridge fdb append 00:00:00:00:00:00 dev vxlan-blue dst $GW1_IP

# Set rp_filter to loose mode
echo 2 > /proc/sys/net/ipv4/conf/vxlan-blue/rp_filter

# Verify
echo '=== VXLAN Interface Status ==='
ip -d link show vxlan-blue
ip addr show vxlan-blue
bridge fdb show dev vxlan-blue
"
```

#### 3.4 Test VXLAN Tunnel Connectivity

```bash
# Test cluster 1 → cluster 2
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ip vrf exec blue ping -c 3 10.255.1.2

# Test cluster 2 → cluster 1
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ip vrf exec blue ping -c 3 10.255.1.1
```

Expected: 0% packet loss, <2ms RTT

---

### 4. Determine Gateway Interface IPs

#### 4.1 Check Blue VRF Routes to Find Interface IPs

```bash
# Cluster 1 - find gateway interface IP (src address)
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'dev ovn-k8s-mp'

# Cluster 2 - find gateway interface IP (src address)
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'dev ovn-k8s-mp'
```

Example output (look at the "src" field to get the interface IP):
- Cluster 1: `172.50.4.0/24 dev ovn-k8s-mp1 proto kernel scope link src 172.50.4.2`
- Cluster 2: `192.168.4.0/24 dev ovn-k8s-mp1 proto kernel scope link src 192.168.4.2`

**Save these values:**
```bash
# Full UDN CIDR ranges (from ClusterUserDefinedNetwork) - USED FOR ROUTES AND POLICIES
C1_CIDR="172.50.0.0/16"     # Cluster 1 full UDN CIDR
C2_CIDR="192.168.0.0/16"    # Cluster 2 full UDN CIDR

# Interface IPs (ovn-k8s-mp interface) - Replace with your actual values
# These are extracted from the allocated subnet routes, used as next-hop gateway IPs
C1_MPIF="172.50.4.2"        # ovn-k8s-mp1 interface IP on cluster 1
C2_MPIF="192.168.4.2"       # ovn-k8s-mp1 interface IP on cluster 2
```

**Note:** The allocated /24 subnets (e.g., 172.50.4.0/24, 192.168.4.0/24) are only used to identify the gateway interface IP addresses. All routes use the full /16 CIDR ranges.

---

### 5. Routing Configuration

#### 5.1 Policy-Based Routing Tables

Configure two routing tables for traffic control:
- **Table 100**: Outbound route via VXLAN tunnel (pod traffic to remote cluster)
- **Table 150**: Inbound route from VXLAN back to OVN (return traffic from remote cluster)

**Important:**
- Both IP rules and routing tables use full /16 CIDR ranges, not individual node /24 allocated subnets
- The allocated subnets are only used to determine the gateway interface IP address
- Table 150 MUST route to the OVN gateway IP (.1), NOT the interface IP (.2)

#### 5.2 Get OVN Gateway IP

Before configuring routes, find the OVN gateway IP (typically .1 in the allocated subnet):

```bash
# Cluster 1 - find OVN gateway IP
C1_GW_IP=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'via.*dev ovn-k8s-mp' | head -1 | awk '{print $3}')

# Cluster 2 - find OVN gateway IP
C2_GW_IP=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'via.*dev ovn-k8s-mp' | head -1 | awk '{print $3}')

echo "Cluster 1 OVN Gateway: $C1_GW_IP (typically 172.50.4.1)"
echo "Cluster 2 OVN Gateway: $C2_GW_IP (typically 192.168.4.1)"
```

#### 5.3 Configure Cluster 1 Routes

```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- bash -c "
# Table 100: Route remote CIDR via VXLAN tunnel
ip route add $C2_CIDR via 10.255.1.2 dev vxlan-blue table 100

# Table 150: Route local CIDR back to OVN gateway (CRITICAL: use .1 gateway IP, not .2 interface IP)
ip route add $C1_CIDR via $C1_GW_IP dev ovn-k8s-mp1 table 150

# Rule 500: Outbound traffic (from local to remote) → VXLAN
ip rule add from $C1_CIDR to $C2_CIDR lookup 100 prio 500

# Rule 501: Inbound traffic (from remote to local) → OVN
ip rule add from $C2_CIDR to $C1_CIDR lookup 150 prio 501

# Verify
echo '=== Routing Tables ==='
echo 'Table 100 (Outbound via VXLAN):'
ip route show table 100
echo -e '\nTable 150 (Inbound to OVN):'
ip route show table 150
echo -e '\nIP Rules:'
ip rule show | grep -E '^500|^501'
"
```

#### 5.4 Configure Cluster 2 Routes

```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- bash -c "
# Table 100: Route remote CIDR via VXLAN tunnel
ip route add $C1_CIDR via 10.255.1.1 dev vxlan-blue table 100

# Table 150: Route local CIDR back to OVN gateway (CRITICAL: use .1 gateway IP, not .2 interface IP)
ip route add $C2_CIDR via $C2_GW_IP dev ovn-k8s-mp1 table 150

# Rule 500: Outbound traffic (from local to remote) → VXLAN
ip rule add from $C2_CIDR to $C1_CIDR lookup 100 prio 500

# Rule 501: Inbound traffic (from remote to local) → OVN
ip rule add from $C1_CIDR to $C2_CIDR lookup 150 prio 501

# Verify
echo '=== Routing Tables ==='
echo 'Table 100 (Outbound via VXLAN):'
ip route show table 100
echo -e '\nTable 150 (Inbound to OVN):'
ip route show table 150
echo -e '\nIP Rules:'
ip rule show | grep -E '^500|^501'
"
```

#### 5.5 Enable IP Forwarding

Enable IP forwarding to allow packets to be forwarded between interfaces.

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  bash -c "echo 1 > /proc/sys/net/ipv4/conf/all/forwarding"

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  bash -c "echo 1 > /proc/sys/net/ipv4/conf/all/forwarding"
```

#### 5.6 Configure iptables FORWARD Rules

Add iptables rules to allow UDN traffic forwarding between VXLAN and OVN interfaces.

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- bash -c "
iptables -I FORWARD -s $C1_CIDR -j ACCEPT
iptables -I FORWARD -d $C1_CIDR -j ACCEPT
iptables -I FORWARD -s $C2_CIDR -j ACCEPT
iptables -I FORWARD -d $C2_CIDR -j ACCEPT
"

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- bash -c "
iptables -I FORWARD -s $C1_CIDR -j ACCEPT
iptables -I FORWARD -d $C1_CIDR -j ACCEPT
iptables -I FORWARD -s $C2_CIDR -j ACCEPT
iptables -I FORWARD -d $C2_CIDR -j ACCEPT
"
```

---

### 6. OVN Logical Router Policy Configuration

#### 6.1 Find OVN Router Names

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ovn-nbctl lr-list | grep blue

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ovn-nbctl lr-list | grep blue
```

Expected: `cluster_udn_blue_ovn_cluster_router`

#### 6.2 Configure OVN Policy on Cluster 1

Add a logical router policy to reroute traffic destined for the remote cluster to the ovn-k8s-mp interface.

```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- bash -c "
ovn-nbctl lr-policy-add cluster_udn_blue_ovn_cluster_router 1000 \
  'ip4.dst == $C2_CIDR' reroute $C1_MPIF

ovn-nbctl lr-policy-list cluster_udn_blue_ovn_cluster_router
"
```

#### 6.3 Configure OVN Policy on Cluster 2

Add a logical router policy to reroute traffic destined for the remote cluster to the ovn-k8s-mp interface.

```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- bash -c "
ovn-nbctl lr-policy-add cluster_udn_blue_ovn_cluster_router 1000 \
  'ip4.dst == $C1_CIDR' reroute $C2_MPIF

ovn-nbctl lr-policy-list cluster_udn_blue_ovn_cluster_router
"
```

---

### 7. SNAT Exemption Configuration

Exempt cross-cluster traffic from SNAT to preserve the original pod source IP for return traffic. This is done by adding the remote cluster CIDR to the `exempted_ext_ips` field of the existing SNAT rule.

#### 7.1 Configure SNAT Exemption on Cluster 1

```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- bash -c '
# Create Address_Set for remote cluster CIDR (cluster 2)
ovn-nbctl create Address_Set name=remote_cluster_cidr addresses="192.168.0.0/16"

# Get the UUID of the address set
ADDR_SET_UUID=$(ovn-nbctl --bare --columns=_uuid find Address_Set name=remote_cluster_cidr)
echo "Address Set UUID: $ADDR_SET_UUID"

# Get the SNAT rule UUID (use your actual allocated subnet)
SNAT_UUID=$(ovn-nbctl --bare --columns=_uuid find NAT type=snat logical_ip="172.50.4.0/24" external_ip="169.254.0.22")
echo "SNAT Rule UUID: $SNAT_UUID"

# Add the address set to exempted_ext_ips
ovn-nbctl set NAT $SNAT_UUID exempted_ext_ips=$ADDR_SET_UUID

# Verify the updated rule
echo -e "\n=== Updated SNAT Rule ==="
ovn-nbctl list NAT $SNAT_UUID | grep -E "uuid|exempted_ext_ips|logical_ip|external_ip"
'
```

#### 7.2 Configure SNAT Exemption on Cluster 2

```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- bash -c '
# Create Address_Set for remote cluster CIDR (cluster 1)
ovn-nbctl create Address_Set name=remote_cluster_cidr addresses="172.50.0.0/16"

# Get the UUID of the address set
ADDR_SET_UUID=$(ovn-nbctl --bare --columns=_uuid find Address_Set name=remote_cluster_cidr)
echo "Address Set UUID: $ADDR_SET_UUID"

# Get the SNAT rule UUID (use your actual allocated subnet)
SNAT_UUID=$(ovn-nbctl --bare --columns=_uuid find NAT type=snat logical_ip="192.168.4.0/24" external_ip="169.254.0.22")
echo "SNAT_UUID: $SNAT_UUID"

# Add the address set to exempted_ext_ips
ovn-nbctl set NAT $SNAT_UUID exempted_ext_ips=$ADDR_SET_UUID

# Verify the updated rule
echo -e "\n=== Updated SNAT Rule ==="
ovn-nbctl list NAT $SNAT_UUID | grep -E "uuid|exempted_ext_ips|logical_ip|external_ip"
'
```

#### 7.3 Verify SNAT Exemption

```bash
# Start tcpdump on cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  timeout 10 tcpdump -i ovn-k8s-mp1 -n -c 5 'icmp' &

# Send ping from cluster 1
sleep 2
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ip vrf exec blue ping -c 3 $C2_MPIF
```

Expected: tcpdump should show actual source IPs from the UDN CIDR (e.g., `172.50.4.6 > 192.168.4.2`), not SNATed to 169.254.0.22.

---

### 8. Non-Gateway Worker Node Configuration

For pods running on **non-gateway worker nodes** to reach the remote cluster, additional configuration is needed on both the worker nodes and gateway nodes.

#### 8.1 Understanding the Traffic Flow for Worker Nodes

**Outbound (Worker Node → Remote Cluster):**
1. Pod on worker node → OVN Blue Router on worker node
2. OVN router policy matches remote CIDR → reroutes to **transit switch IP** (not ovn-k8s-mp)
3. Transit switch forwards to gateway node's ovn-k8s-mp1
4. Gateway node receives on ovn-k8s-mp1 → rule 499 → table 100 → VXLAN tunnel

**Inbound (Remote Cluster → Worker Node):**
1. VXLAN tunnel → Gateway node
2. Gateway static route sends to ovn-k8s-mp1
3. OVN distributes to worker node pod

#### 8.2 Get Transit Switch IP from Gateway Node

The correct transit switch IP is found in the gateway node annotation `k8s.ovn.org/node-transit-switch-port-ifaddr`:

```bash
# Cluster 1 - get transit switch IP from gateway node annotation
C1_TRANSIT_IP=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get node $GW1_NODE -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/node-transit-switch-port-ifaddr}' | \
  jq -r '.ipv4' | cut -d'/' -f1)

# Cluster 2 - get transit switch IP from gateway node annotation
C2_TRANSIT_IP=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get node $GW2_NODE -o jsonpath='{.metadata.annotations.k8s\.ovn\.org/node-transit-switch-port-ifaddr}' | \
  jq -r '.ipv4' | cut -d'/' -f1)

echo "Cluster 1 Transit Switch IP: $C1_TRANSIT_IP"
echo "Cluster 2 Transit Switch IP: $C2_TRANSIT_IP"
```

**Note:** Both clusters use the same transit switch IP (100.88.0.8) because this is the gateway node's port on the OVN transit switch.

#### 8.3 Get Worker Node Details

```bash
# Cluster 1 - get worker node and OVN pod
WORKER1_NODE=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get pod -n blue-ns blue-pod-worker -o jsonpath='{.spec.nodeName}')
OVN_WORKER1=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl get pods -n openshift-ovn-kubernetes -o wide | grep $WORKER1_NODE | awk '{print $1}')

# Cluster 2 - get worker node and OVN pod
WORKER2_NODE=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get pod -n blue-ns blue-pod-worker -o jsonpath='{.spec.nodeName}')
OVN_WORKER2=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl get pods -n openshift-ovn-kubernetes -o wide | grep $WORKER2_NODE | awk '{print $1}')

echo "Cluster 1 Worker: $WORKER1_NODE, OVN Pod: $OVN_WORKER1"
echo "Cluster 2 Worker: $WORKER2_NODE, OVN Pod: $OVN_WORKER2"
```

#### 8.4 Get Worker Node Interface IP

```bash
# Cluster 1 - get worker's ovn-k8s-mp1 interface IP
WORKER1_MPIF=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER1 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'dev ovn-k8s-mp' | grep 'src' | awk '{print $NF}')

# Cluster 2 - get worker's ovn-k8s-mp1 interface IP
WORKER2_MPIF=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER2 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'dev ovn-k8s-mp' | grep 'src' | awk '{print $NF}')

echo "Cluster 1 Worker MP IP: $WORKER1_MPIF"
echo "Cluster 2 Worker MP IP: $WORKER2_MPIF"
```

#### 8.5 Configure OVN Logical Router Policy on Worker Nodes

Add router policy on worker node's OVN router to reroute remote traffic to transit switch:

**Cluster 1 Worker:**
```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER1 -c ovnkube-controller -- \
  ovn-nbctl lr-policy-add cluster_udn_blue_ovn_cluster_router 1000 \
    "ip4.dst == $C2_CIDR" reroute $C1_TRANSIT_IP
```

**Cluster 2 Worker:**
```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER2 -c ovnkube-controller -- \
  ovn-nbctl lr-policy-add cluster_udn_blue_ovn_cluster_router 1000 \
    "ip4.dst == $C1_CIDR" reroute $C2_TRANSIT_IP
```

#### 8.6 Get Worker Node OVN Gateway IP

```bash
# Cluster 1 - find worker OVN gateway IP
WORKER1_GW_IP=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER1 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'via.*dev ovn-k8s-mp' | head -1 | awk '{print $3}')

# Cluster 2 - find worker OVN gateway IP
WORKER2_GW_IP=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER2 -c ovnkube-controller -- \
  ip route show vrf blue | grep 'via.*dev ovn-k8s-mp' | head -1 | awk '{print $3}')

echo "Cluster 1 Worker OVN Gateway: $WORKER1_GW_IP"
echo "Cluster 2 Worker OVN Gateway: $WORKER2_GW_IP"
```

#### 8.7 Configure IP Rules and Routes on Worker Nodes

**Cluster 1 Worker:**
```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER1 -c ovnkube-controller -- bash -c "
# Worker nodes don't have VXLAN, so no table 100
# Traffic goes through OVN to gateway node

# Table 150: Route local CIDR back to OVN (for return traffic)
ip route add $C1_CIDR via $WORKER1_GW_IP dev ovn-k8s-mp1 table 150

# Rule 501: Return traffic from remote cluster
ip rule add from $C2_CIDR to $C1_CIDR lookup 150 prio 501

# Verify
echo '=== Routing Configuration ==='
echo 'Table 150 (return to OVN):'
ip route show table 150
echo -e '\nIP Rules:'
ip rule show | grep 501
"
```

**Cluster 2 Worker:**
```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER2 -c ovnkube-controller -- bash -c "
# Worker nodes don't have VXLAN, so no table 100
# Traffic goes through OVN to gateway node

# Table 150: Route local CIDR back to OVN (for return traffic)
ip route add $C2_CIDR via $WORKER2_GW_IP dev ovn-k8s-mp1 table 150

# Rule 501: Return traffic from remote cluster
ip rule add from $C1_CIDR to $C2_CIDR lookup 150 prio 501

# Verify
echo '=== Routing Configuration ==='
echo 'Table 150 (return to OVN):'
ip route show table 150
echo -e '\nIP Rules:'
ip rule show | grep 501
"
```

#### 8.8 Add OVN Static Route on Gateway Nodes

Add static route in OVN to enable worker node pod traffic to reach the remote cluster:

**Cluster 1 Gateway:**
```bash
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ovn-nbctl lr-route-add cluster_udn_blue_ovn_cluster_router $C2_CIDR $C1_MPIF
```

**Cluster 2 Gateway:**
```bash
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ovn-nbctl lr-route-add cluster_udn_blue_ovn_cluster_router $C1_CIDR $C2_MPIF
```

#### 8.9 Enable IP Forwarding on Worker Nodes

```bash
# Cluster 1 Worker
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER1 -c ovnkube-controller -- \
  bash -c "echo 1 > /proc/sys/net/ipv4/conf/all/forwarding"

# Cluster 2 Worker
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER2 -c ovnkube-controller -- \
  bash -c "echo 1 > /proc/sys/net/ipv4/conf/all/forwarding"
```

#### 8.10 Configure iptables FORWARD Rules on Worker Nodes

```bash
# Cluster 1 Worker
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER1 -c ovnkube-controller -- bash -c "
iptables -I FORWARD -s $C1_CIDR -j ACCEPT
iptables -I FORWARD -d $C1_CIDR -j ACCEPT
iptables -I FORWARD -s $C2_CIDR -j ACCEPT
iptables -I FORWARD -d $C2_CIDR -j ACCEPT
"

# Cluster 2 Worker
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_WORKER2 -c ovnkube-controller -- bash -c "
iptables -I FORWARD -s $C1_CIDR -j ACCEPT
iptables -I FORWARD -d $C1_CIDR -j ACCEPT
iptables -I FORWARD -s $C2_CIDR -j ACCEPT
iptables -I FORWARD -d $C2_CIDR -j ACCEPT
"
```

---

### 9. Test Pod Deployment and Connectivity

#### 9.1 Create Test Pods

**Cluster 1:**
```bash
cat <<EOF | KUBECONFIG=/path/to/cluster1/auth/kubeconfig kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: blue-pod-1
  namespace: blue-ns
spec:
  nodeSelector:
    kubernetes.io/hostname: $GW1_NODE
  tolerations:
  - key: node-role.submariner.io/gateway
    operator: Exists
  containers:
  - name: netshoot
    image: nicolaka/netshoot:latest
    command: ["sleep", "infinity"]
EOF
```

**Cluster 2:**
```bash
cat <<EOF | KUBECONFIG=/path/to/cluster2/auth/kubeconfig kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: blue-pod-2
  namespace: blue-ns
spec:
  nodeSelector:
    kubernetes.io/hostname: $GW2_NODE
  tolerations:
  - key: node-role.submariner.io/gateway
    operator: Exists
  containers:
  - name: netshoot
    image: nicolaka/netshoot:latest
    command: ["sleep", "infinity"]
EOF
```

#### 9.2 Wait for Pods and Get IPs

```bash
# Wait for pods
sleep 30

# Get pod IPs from OVN
POD1_IP=$(KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ovn-nbctl get logical_switch_port "blue.ns.blue_blue-ns_blue-pod-1" addresses | \
  grep -oE '172\.50\.[0-9]+\.[0-9]+')

POD2_IP=$(KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ovn-nbctl get logical_switch_port "blue.ns.blue_blue-ns_blue-pod-2" addresses | \
  grep -oE '192\.168\.[0-9]+\.[0-9]+')

echo "Pod 1 IP: $POD1_IP"
echo "Pod 2 IP: $POD2_IP"
```

#### 9.3 Test Cross-Cluster Connectivity

```bash
# Test from cluster 1 pod → cluster 2 pod
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n blue-ns blue-pod-1 -- ping -c 5 $POD2_IP

# Test from cluster 2 pod → cluster 1 pod
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n blue-ns blue-pod-2 -- ping -c 5 $POD1_IP
```

---

## Troubleshooting

### Check VXLAN Status

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  bash -c "ip link show vxlan-blue; bridge fdb show dev vxlan-blue"

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  bash -c "ip link show vxlan-blue; bridge fdb show dev vxlan-blue"
```

### Check Routing Rules

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  bash -c "ip rule list; ip route show table 149; ip route show table 150"

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  bash -c "ip rule list; ip route show table 149; ip route show table 150"
```

### Check OVN Policies

```bash
# Cluster 1
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  ovn-nbctl lr-policy-list cluster_udn_blue_ovn_cluster_router

# Cluster 2
KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- \
  ovn-nbctl lr-policy-list cluster_udn_blue_ovn_cluster_router
```

### Packet Capture

```bash
# On cluster 1, capture VXLAN traffic
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- \
  tcpdump -i br-ex -n 'udp port 4800' -c 20 -v
```

---

## Cleanup

```bash
# Delete pods
KUBECONFIG=/path/to/cluster1/auth/kubeconfig kubectl delete pod blue-pod-1 -n blue-ns
KUBECONFIG=/path/to/cluster2/auth/kubeconfig kubectl delete pod blue-pod-2 -n blue-ns

# Delete UDN
KUBECONFIG=/path/to/cluster1/auth/kubeconfig kubectl delete clusteruserdefinednetwork blue
KUBECONFIG=/path/to/cluster2/auth/kubeconfig kubectl delete clusteruserdefinednetwork blue

# Delete VXLAN (if needed)
KUBECONFIG=/path/to/cluster1/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD1 -c ovnkube-controller -- ip link delete vxlan-blue

KUBECONFIG=/path/to/cluster2/auth/kubeconfig \
  kubectl exec -n openshift-ovn-kubernetes $OVN_POD2 -c ovnkube-controller -- ip link delete vxlan-blue
```

---

## Summary

This POC demonstrates cross-cluster UDN connectivity using:

1. **VXLAN Tunnels** - Layer 2 overlay between gateway nodes (port 4800, VNI 100)
2. **Policy-Based Routing** - VRF-based routing with tables 100/149/150 to control traffic flow
3. **OVN Logical Router Policies** - Reroute remote traffic to transit switch (worker nodes) or ovn-k8s-mp interface (gateway nodes)
4. **SNAT Exemption** - Preserve pod source IPs using `exempted_ext_ips` field
5. **IP Forwarding & iptables** - Enable packet forwarding between VXLAN and OVN interfaces
6. **Worker Node Configuration** - IP rules 149/150 and OVN router policy to transit switch IP

### Traffic Flow

**Gateway Node Pods:**
```
Pod → OVN Router → ovn-k8s-mp1 → Rule 499 → Table 100 → VXLAN Tunnel → Remote Cluster
```

**Worker Node Pods:**
```
Pod → OVN Router → Transit Switch → Gateway Node ovn-k8s-mp1 → Rule 499 → Table 100 → VXLAN Tunnel → Remote Cluster
```

**Return Traffic (to any node):**
```
Remote Cluster → VXLAN Tunnel → Gateway Node VRF → Static Route → ovn-k8s-mp1 → OVN → Pod
```

### Key Configuration Points

**General:**
- **All routes use full /16 CIDR ranges** - Both IP rules, routing table entries, and OVN policies use the full UDN CIDR (e.g., 172.50.0.0/16, 192.168.0.0/16)
- **Allocated /24 subnets are NOT used for routes** - They only help determine the gateway interface IP address (next-hop) and transit switch IP
- SNAT exemption requires creating an Address_Set with the remote cluster full CIDR
- IP forwarding must be enabled on all nodes (gateway and worker)
- iptables FORWARD rules must allow UDN traffic for the full CIDRs on all nodes

**Gateway Nodes:**
- Create VXLAN tunnel interface (vxlan-blue) in blue VRF
- Configure IP rules 499, 500, 501
- Configure routing tables 100 (VXLAN), 149, 150
- Add static route in VRF blue for remote CIDR → ovn-k8s-mp1 (for return traffic)
- OVN router policy reroutes to ovn-k8s-mp interface IP

**Worker Nodes:**
- NO VXLAN tunnel
- Configure IP rules 500, 501 only (no rule 499)
- Configure routing tables 149, 150 only (no table 100)
- OVN router policy reroutes to **transit switch IP** (e.g., 172.50.4.1)
- Transit switch forwards traffic to gateway node
