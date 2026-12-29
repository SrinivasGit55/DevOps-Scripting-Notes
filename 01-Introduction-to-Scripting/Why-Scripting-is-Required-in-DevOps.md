# Why Scripting Is Required in DevOps

## 1. What Is Scripting?

Scripting is the process of writing a set of instructions that a computer can execute to complete a task automatically.

A script usually combines commands with programming logic such as:

- Variables to store values.
- Conditions to make decisions.
- Loops to repeat operations.
- Functions to organize reusable instructions.
- User input and command-line arguments.
- File and text processing.
- Error handling and exit statuses.

For example, instead of manually checking filesystem usage every time, a script can run a command and display the result:

```bash
#!/bin/bash
echo "Filesystem usage:"
df -h
```

The first line identifies the interpreter used to execute the script. In this example, it is Bash.

A script does not necessarily replace an existing tool. It often combines existing commands and tools into a repeatable workflow.

## 2. Why Is Scripting Important in DevOps?

DevOps involves repeatable work across development, testing, deployment, and production environments. Performing every operational task manually can be slow and inconsistent.

Scripting helps in the following ways:

### 2.1 Automation

Tasks that are performed repeatedly can be automated.

Examples:

- Checking server health.
- Creating directories and preparing environments.
- Deploying an application.
- Taking backups.
- Cleaning old log files.

### 2.2 Consistency

A script can execute the same defined steps each time. This reduces differences caused by manual execution.

### 2.3 Reducing human error

Manual work can involve missed commands, incorrect paths, or forgotten steps. Validation and error handling in scripts help reduce these mistakes.

### 2.4 Saving time

A task that requires several manual commands can be performed through one script or scheduled workflow.

### 2.5 Troubleshooting and visibility

Scripts can collect system information, inspect processes, check services, read logs, and report failures. This helps an engineer investigate problems more consistently.

### 2.6 Integration

Scripts can connect command-line utilities, applications, cloud APIs, and CI/CD tools when a complete workflow is not available directly.

### 2.7 Relationship with DevOps tools

Scripting complements tools such as Jenkins, Ansible, Terraform, Docker, and Kubernetes. It does not replace their main responsibilities.

For example:

- Jenkins can run scripts as part of a pipeline.
- Ansible can execute commands and scripts on managed machines.
- Terraform provisions infrastructure; scripts may support preparation or validation tasks.
- Docker packages an application; scripts can support image checks or container operations.
- Kubernetes manages workloads; scripts can help with diagnostics and operational tasks.

## 3. Common Scripting and Automation Languages

Different languages are useful for different environments and tasks.

| Language | Common use in DevOps | Typical reason to use it |
|---|---|---|
| Bash | Linux administration, command orchestration, server automation | Works naturally with Unix/Linux command-line tools |
| Python | Automation, APIs, data processing, cloud SDKs, monitoring utilities | Supports larger logic, structured data, and reusable modules |
| PowerShell | Windows administration and cross-platform automation | Integrates well with Windows and Microsoft environments |
| Groovy | Jenkins pipeline logic and automation | Commonly used to define Jenkins pipelines |
| JavaScript / Node.js | Web tooling, automation utilities, API-based tasks | Useful in JavaScript-based toolchains |
| Ruby | Configuration management and automation ecosystems | Used by some infrastructure and automation tools |

### Configuration and instruction formats are not all scripting languages

The following are important in DevOps, but they should be distinguished from general-purpose scripting languages:

- **YAML:** A human-readable data serialization format commonly used for configuration, such as Docker Compose and Kubernetes manifests.
- **JSON:** A data interchange format often used by APIs and configuration files.
- **HCL:** HashiCorp Configuration Language, used by Terraform to describe infrastructure.
- **Dockerfile:** A text file containing instructions used to build a container image.

These formats describe data, configuration, infrastructure, or build steps. They are not general-purpose scripting languages in the same sense as Bash or Python.

## 4. Where Do We Use Scripting in DevOps?

### 4.1 Linux and server administration

- Create, move, copy, and remove files or directories.
- Manage users, permissions, and groups.
- Install or configure packages.
- Check disk and memory usage.
- Collect system information.

### 4.2 Resource monitoring

Scripts can collect resource information and alert an engineer when a defined threshold is crossed.

Important areas include CPU, memory, storage, processes, and—where available—GPU resources.

### 4.3 Application and service operations

- Check whether an application process is running.
- Check whether a system service is active.
- Inspect application logs.
- Start or restart services when permitted.
- Validate an application endpoint.

A running process alone does not prove that an application is healthy. A process check should be combined with an appropriate service or application-level health check.

### 4.4 CI/CD pipelines

Scripts can perform tasks such as:

- Preparing build environments.
- Running tests and validation commands.
- Packaging build outputs.
- Performing deployment checks.
- Collecting logs when a pipeline fails.

### 4.5 Cloud operations

Scripts can use cloud command-line tools, APIs, and SDKs to query or automate supported cloud resources. Access should follow least-privilege permissions, and credentials should not be hard-coded.

### 4.6 Containers and Kubernetes

Scripts can assist with image checks, container diagnostics, log collection, deployment validation, and operational reporting. The container platform or Kubernetes should still manage the lifecycle of workloads.

## 5. Understanding System Resources Before Monitoring Them

A DevOps engineer should understand what each resource represents before writing monitoring scripts.

### 5.1 CPU (Central Processing Unit)

The CPU executes instructions and performs general-purpose processing.

Useful CPU information includes:

- **CPU utilization:** How much processing capacity is being used.
- **CPU cores:** Processing units available to the operating system.
- **Load average:** A measure of system demand, including runnable tasks and certain tasks waiting in uninterruptible sleep. It is not the same as CPU utilization.
- **User time:** CPU time spent running user-space processes.
- **System time:** CPU time spent in the kernel.
- **Idle time:** Time when the CPU is not doing work.
- **I/O wait:** Time CPUs are idle while I/O operations are outstanding; interpretation depends on the workload and system.

Useful commands:

```bash
top
htop
lscpu
mpstat
vmstat
```

Examples of scripting tasks:

- Collect CPU utilization at regular intervals.
- Report high CPU usage.
- Identify processes consuming significant CPU.
- Save measurements for later investigation.

### 5.2 RAM (Memory)

RAM is the working memory used by running programs and the operating system. It is different from persistent disk storage.

Useful memory information includes:

- Total memory.
- Used memory.
- Available memory.
- Cache and buffers.
- Swap usage.

Command:

```bash
free -h
```

On Linux, memory shown as cache or buffers is often reclaimable. Therefore, the **available** value is generally more useful than treating all non-free memory as unavailable.

Examples of scripting tasks:

- Check available memory.
- Report high memory pressure.
- Identify processes using large amounts of RAM.
- Track swap usage.

### 5.3 Storage and disk

Storage holds persistent data such as application files, logs, databases, and backups.

Useful information includes:

- Total, used, and available filesystem capacity.
- Mounted filesystems and mount points.
- Directory sizes.
- Block devices and partitions.
- Disk I/O activity.
- Inode usage.

Useful commands:

```bash
df -h
du -sh /var/log
lsblk
iostat
df -i
```

What they show:

- `df -h`: Filesystem capacity and usage in human-readable units.
- `du -sh /var/log`: Total size of the specified directory.
- `lsblk`: Block devices and their layout.
- `iostat`: CPU and device I/O statistics, when the relevant utility is installed.
- `df -i`: Inode usage.

Examples of scripting tasks:

- Alert when a filesystem crosses a usage threshold.
- Find directories consuming significant space.
- Check inode exhaustion.
- Collect disk I/O information during troubleshooting.

### 5.4 Processes

A process is a running instance of a program. The operating system assigns it a process ID (PID).

Useful process information includes:

- Process name and PID.
- CPU and memory consumption.
- Process owner.
- Process state.
- Parent-child process relationship.

Useful commands:

```bash
ps aux
ps -ef
top
pgrep -a nginx
```

Examples of scripting tasks:

- Check whether an expected process exists.
- Identify high-resource processes.
- Collect process information for troubleshooting.
- Report when an expected application process is missing.

Remember: a process can exist while the application is still unable to serve requests. Use an application health endpoint or another functional check when possible.

### 5.5 GPU (Graphics Processing Unit)

A GPU is a processor designed to handle many operations in parallel. GPUs are commonly used for graphics, scientific computing, and workloads such as machine learning and AI.

GPU monitoring may include:

- GPU utilization.
- GPU memory (VRAM) usage.
- Temperature.
- Power consumption.
- Clock speeds.
- Processes using the GPU.

Examples of vendor-specific tools:

```bash
nvidia-smi
rocm-smi
intel_gpu_top
```

Tool availability depends on the GPU hardware, operating system, and installed drivers. For example, `nvidia-smi` is used with supported NVIDIA GPUs and drivers. Not every server has a GPU, and not every process uses one.

Examples of scripting tasks:

- Collect GPU utilization and memory information.
- Identify GPU resource pressure.
- Record GPU metrics for AI or compute workloads.
- Report temperature or utilization thresholds where supported.

## 6. Examples of Practical DevOps Automation

| Task | What a script can do | Example commands or tools |
|---|---|---|
| System information | Collect hostname, OS, uptime, and system details | `hostname`, `uname`, `uptime` |
| CPU monitoring | Read CPU statistics and identify high usage | `top`, `mpstat`, `vmstat` |
| Memory monitoring | Report available memory and swap usage | `free`, `ps` |
| Disk monitoring | Check filesystem capacity and inode usage | `df`, `du`, `df -i` |
| Process monitoring | Find processes and inspect resource usage | `ps`, `pgrep`, `top` |
| Service monitoring | Check service state and report failures | `systemctl` |
| Log monitoring | Search logs for errors or selected patterns | `grep`, `awk`, `journalctl` |
| Backup automation | Create and verify backup archives | `tar`, `rsync` |
| Cleanup automation | Remove eligible old temporary files or logs | `find` |
| Deployment automation | Run defined deployment and validation steps | Shell commands, application tools |
| GPU monitoring | Collect supported GPU metrics | Vendor-specific GPU utilities |

These are examples of possible automation tasks. A production script should validate inputs, handle errors, log its actions, and protect important data.

## 7. Bash vs Python: When Should We Use Each?

| Area | Bash | Python |
|---|---|---|
| Main strength | Orchestrating shell commands | General-purpose automation and application logic |
| Best suited for | Linux command-line tasks and short system scripts | Complex workflows, APIs, data processing, and reusable tools |
| Command execution | Natural and direct | Supported through modules such as `subprocess` |
| Structured data | Possible, but can become difficult for complex data | Strong support for JSON, YAML libraries, and other data formats |
| Code organization | Functions and shell scripts | Modules, packages, classes, and functions |
| Typical DevOps examples | Disk checks, service checks, file operations | Cloud automation, API integration, reports, and monitoring tools |

A practical approach is to learn Bash first for Linux command-line automation, then Python for tasks that require more extensive logic, structured data, or API integration. The best choice also depends on the environment and tools available.

## 8. Good Practices for Writing Automation Scripts

1. Make inputs and expected effects clear.
2. Validate arguments, permissions, and prerequisites before making changes.
3. Prefer idempotent operations where possible, so rerunning a script does not create unintended duplicate effects.
4. Use meaningful exit statuses; a non-zero status should indicate failure.
5. Display useful error messages and record relevant logs.
6. Keep credentials out of source code and logs. Use an approved secret store or secure environment injection.
7. Test scripts in a safe development environment before using them in production.
8. Be careful with destructive commands such as deleting files or changing permissions.
9. Keep scripts small, readable, version-controlled, and documented.
10. Add monitoring and authorization safeguards for production-impacting actions.

## 9. Suggested Learning Sequence

A useful learning order for DevOps scripting is:

1. Understand why scripting is needed and where it is used.
2. Learn Bash fundamentals: commands, variables, permissions, input, conditions, loops, functions, arrays, and command substitution.
3. Practise Linux automation tasks such as system information, CPU, memory, disk, process, and service checks.
4. Learn Python fundamentals.
5. Use Python for structured data, APIs, cloud automation, and larger reusable scripts.
6. Connect scripts to CI/CD and infrastructure workflows.

## 10. Key Takeaways

- Scripting automates repeatable tasks and makes operational workflows more consistent.
- Bash is especially useful for Linux command-line automation.
- Python is useful when automation requires more complex logic, structured data, or API interaction.
- CPU, RAM, storage, processes, and GPU represent different parts of system resource usage and should be monitored appropriately.
- GPU monitoring depends on available hardware and vendor tooling.
- Scripting supports DevOps platforms and workflows; it does not replace tools such as Jenkins, Ansible, Terraform, Docker, or Kubernetes.
- Reliable automation requires validation, error handling, security, testing, and careful control of production changes.
