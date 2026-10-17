<!-- obsidian --><h1 data-heading="Runbook — Full Host Disaster Recovery">Runbook — Full Host Disaster Recovery</h1>
<p><strong>Failure scope:</strong> entire Proxmox host, VM 200, two clusters, HAProxy and Tailscale router unavailable.</p>
<h2 data-heading="Dependency gates">Dependency gates</h2>

Needed | If unavailable | Alternate / response
-- | -- | --
Provider Proxmox console | Cannot initialize host | Provider out-of-band recovery required
Recovery ZIP and physical password | Cannot recover credentials | Escalate to authorized custodian/offline backup
GitHub | No fresh clone | Use verified offline Git copy from recovery archive
R2 | Cannot restore backups/state | Restore only independent layers; wait for access
GHCR | Images unavailable | Infrastructure may recover, applications may wait
Cloudflare API/DNS | DNS not yet updated | Recover internal network/cluster first; reconcile later


<h2 data-heading="Phased recovery">Phased recovery</h2>
<ol>
<li><strong>Triage/record</strong> outage, protect any surviving hardware and backups. Open major GitHub Issue when available.</li>
<li><strong>Prepare replacement:</strong> install Proxmox; enter new public IP, gateway/interface details and VLAN 77 configuration. Validate provider console reachability.</li>
<li><strong>Laptop/VM200:</strong> decrypt secure recovery kit on trusted laptop, verify scripts, bootstrap VM 200, transfer only necessary credentials.</li>
<li><strong>Choose one state strategy</strong>, after reading current resource inventory and archived state:
<ul>
<li><strong>S1 Restore &#x26; reconcile:</strong> fetch encrypted previous Proxmox state, inspect resource addresses/IDs, reconcile or import bootstrap VM200; plan; approve expected replacements.</li>
<li><strong>S2 Fresh Proxmox state:</strong> archive untouched old state, initialize clean Proxmox state, import any bootstrap-managed resources, plan for recreated VMs; preserve separate Cloudflare state.</li>
<li>In both strategies never automatically run <code>tofu apply</code> without comparing plan to intended resources. Keep backups of both previous and new states.</li>
</ul>
</li>
<li><strong>Rebuild private infrastructure:</strong> OpenTofu/Ansible create VMs 201–203 and 211–213; configure two K3s embedded etcd clusters, Flannel, kube-vip API and ingress VIPs. Preserve reserved addresses where possible.</li>
<li><strong>Bootstrap platform:</strong> Ansible installs initial ingress/Argo CD and read-only repo access. Argo CD manages platform services, Sealed Secrets and CNPG thereafter.</li>
<li><strong>Restore secret material:</strong> K3s tokens/encryption keys when restoring compatible snapshots, both distinct Sealed Secrets private keys, database credentials and service tokens.</li>
<li><strong>Restore persistent data:</strong> recover etcd as needed, CloudNativePG physical backup + WAL PITR, Jenkins home, monitoring if useful. Verify checksums, integrity and application behavior.</li>
<li><strong>Restore external routing:</strong> configure Proxmox IP forwarding/DNAT and return path, HAProxy SNI, API/ingress VIPs, Cloudflare state and DNS records for <strong>new</strong> public IP, Access settings, Tailscale. Do not publish private consoles.</li>
<li><strong>Acceptance:</strong> run smoke tests, data-consistency checks, GitOps sync and alert tests; record restore time, RPO measured and all exceptions.</li>
</ol>
<h2 data-heading="State safety and no-duplicate rule">State safety and no-duplicate rule</h2>
<p>Bootstrap of VM200 is deliberately external to normal OpenTofu creation until adopted/imported. OpenTofu plan must not create an accidental second VM200, replace live disks unexpectedly, or delete unexamined resources. Cloudflare state remains separate from Proxmox state, even if Proxmox state is recreated from scratch.</p>
<h2 data-heading="After-action">After-action</h2>
<p>Rotate credentials only if compromise or policy requires it. Update encrypted recovery ZIP and its cloud copies when secrets or bootstrap instructions change; verify physical password access; open GitHub issues for defective runbook steps.</p>