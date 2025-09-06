# ansible-role-homebrew-consul

This Ansible role sets up Consul as a client agent on systems with Homebrew. It uses [HashiCorp's Homebrew tap][1] to install Consul binaries, creates configuration files, and enables the service via `brew services`.

The role configures Consul as a **client agent** that can join an existing Consul cluster, participate as a cluster member, and register local services. It assumes that a Consul cluster is already running on the network that this agent will join.

[1]: https://www.hashicorp.com/en/blog/announcing-hashicorp-homebrew-tap

**Supported Platforms**: macOS and Linux systems with Homebrew installed (x86_64 and ARM64)

This role is designed for personal use but is forkable for others' purposes.

## Requirements

- Homebrew must be installed on the target system
- Ansible >= 2.9
- `community.general` collection
- **An existing Consul cluster** running on your network (this role configures client agents, not servers)

## Installation

### From Git Repository

Create a `requirements.yml` file:

```yaml
---
roles:
  - name: homebrew_consul
    src: https://github.com/sandipb/ansible-role-homebrew-consul.git
    version: main
```

Then install:

```bash
ansible-galaxy install -r requirements.yml
```

## Role Variables

### Homebrew Configuration
```yaml
homebrew_consul_tap: "hashicorp/tap"
homebrew_consul_package: "hashicorp/tap/consul"
```

### Consul Directories
```yaml
consul_config_dir: "{{ homebrew_prefix }}/etc/consul"
consul_config_file: "{{ consul_config_dir }}/consul.hcl"
consul_data_dir: "{{ homebrew_prefix }}/var/lib/consul"
```

### Consul Agent Configuration
```yaml
consul_datacenter: "dc1"
consul_node_name: "{{ ansible_hostname }}"
consul_bind_addr: "127.0.0.1"
consul_client_addr: "127.0.0.1"
consul_server: false
consul_log_level: "INFO"
```

### UI Configuration
```yaml
consul_ui_config:
  enabled: false  # Disabled by default for client-only setups
```

### Ports Configuration
```yaml
consul_ports:
  grpc: 8502
  http: 8500
  https: -1
  serf_lan: 8301
  serf_wan: 8302
  server: 8300
  sidecar_min_port: 21000
  sidecar_max_port: 21255
  expose_min_port: 21500
  expose_max_port: 21755
```

### Connect/Service Mesh
```yaml
consul_connect:
  enabled: false  # Disabled by default for simple client setups
```

### Cluster Joining
```yaml
consul_retry_join: []  # List of existing cluster members to join
# Example: 
# consul_retry_join: 
#   - "consul-server-1.example.com"
#   - "consul-server-2.example.com"
#   - "10.0.1.10"
```

### Service Management
```yaml
consul_enable_service: true  # Enable the service
consul_start_service: true   # Start the service immediately
```

### Security Settings
```yaml
consul_encrypt_verify_incoming: true
consul_encrypt_verify_outgoing: true
consul_verify_server_hostname: false
```

## Example Playbook

```yaml
---
- hosts: localhost
  roles:
    - homebrew_consul
```

### Joining an Existing Cluster
To join an existing Consul cluster, configure the `consul_retry_join` variable with the addresses of existing cluster members:

```yaml
---
- hosts: localhost
  roles:
    - role: homebrew_consul
      vars:
        consul_datacenter: "production"  # Must match existing cluster
        consul_retry_join:
          - "consul-server-1.company.com"
          - "consul-server-2.company.com"
          - "consul-server-3.company.com"
        consul_node_name: "{{ ansible_hostname }}"
```

### Custom Configuration Example
```yaml
---
- hosts: localhost
  roles:
    - role: homebrew_consul
      vars:
        consul_datacenter: "home"
        consul_node_name: "my-laptop"
        consul_log_level: "DEBUG"
        consul_retry_join:
          - "192.168.1.100"
          - "192.168.1.101"
        consul_ui_config:
          enabled: true  # Enable UI for local development
        consul_connect:
          enabled: true   # Enable service mesh if needed
```

## Service Registration

Once the agent is running and connected to the cluster, you can register local services using Consul's HTTP API or by placing service definition files in the configuration directory. For example:

```bash
# Register a service via HTTP API
curl -X PUT http://localhost:8500/v1/agent/service/register \
  -d '{
    "ID": "my-web-service",
    "Name": "web",
    "Port": 8080,
    "Check": {
      "HTTP": "http://localhost:8080/health",
      "Interval": "10s"
    }
  }'

# Check cluster members
consul members

# Check services
consul catalog services
```

## Tags

The role supports the following tags for selective execution:
- `consul` - All consul-related tasks
- `install` - Installation tasks only
- `config` - Configuration tasks only  
- `service` - Service management tasks only
## License

This role is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
