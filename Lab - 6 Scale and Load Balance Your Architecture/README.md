# Lab 6: Scale and Load Balance Your Architecture

Hands-on AWS lab covering **Elastic Load Balancing (ELB)** and **EC2 Auto Scaling**: take a single web server and turn it into a fault-tolerant, self-scaling architecture.

**Region:** `us-east-1` (N. Virginia) | **Duration:** ~30 min

---

## Objectives

- Create an Amazon Machine Image (AMI) from a running instance
- Create an Application Load Balancer and a target group
- Create a launch template and an Auto Scaling group
- Automatically scale instances based on CPU load
- Monitor the infrastructure with Amazon CloudWatch alarms

---

## Architecture

![Final architecture](Assets/senario.png)

Internet traffic enters through the **Application Load Balancer** in the public subnets and is forwarded to **Web Instances** managed by an **Auto Scaling group** in the private subnets, spread across two Availability Zones.

| Component | Role |
|---|---|
| Application Load Balancer | Distributes incoming HTTP traffic (Layer 7) across healthy instances |
| Auto Scaling group | Keeps between 2 and 6 instances running and adds/removes them based on CPU |
| Private subnets | Web instances are not directly reachable from the internet |
| Two Availability Zones | The application stays up if one zone fails |

---

## Resource Names

Names must match exactly (case-sensitive) for the lab grader.

| Resource | Name |
|---|---|
| AMI | `WebServerAMI` |
| Target group | `LabGroup` |
| Load balancer | `LabELB` |
| Launch template | `LabConfig` |
| Auto Scaling group | `Lab Auto Scaling Group` |
| Scaling policy | `LabScalingPolicy` |
| Instance tag (`Name`) | `Lab Instance` |

---

## Task 1: Create an AMI

An AMI is a snapshot of the server's boot disk, so every new instance launches with identical content.

1. **EC2 → Instances**, wait until **Web Server 1** shows `2/2 checks passed`
2. Select **Web Server 1** → **Actions → Image and templates → Create image**
   - Image name: `WebServerAMI`
   - Image description: `Lab AMI for Web Server`
3. Choose **Create image**

![AMI](Assets/Ami.png)

> The AMI must reach the **Available** state before it can be used in the launch template.

---

## Task 2: Create a Load Balancer

### 2.1 Target group

The target group is the list of instances the load balancer sends traffic to.

1. **EC2 → Target Groups → Create target group**
2. Target type: **Instances**
3. Name: `LabGroup`
4. Protocol/Port: **HTTP : 80**
5. VPC: **Lab VPC**
6. **Next**, skip registering targets (the Auto Scaling group registers them), then **Create target group**

![Target group](Assets/Loadbalancer-Group.png)

> **Protocol must be HTTP.** An Application Load Balancer works with HTTP/HTTPS only, and the protocol can't be changed after the target group is created. If you pick TCP by mistake, delete the group and recreate it.

![Target group](Assets/HTTp.png)

### 2.2 Application Load Balancer

1. **EC2 → Load Balancers → Create load balancer → Application Load Balancer**
2. Name: `LabELB`
3. **Network mapping**
   - VPC: **Lab VPC**
   - AZ 1 → **Public Subnet 1**
   - AZ 2 → **Public Subnet 2**
4. **Security groups:** select **Web Security Group** and remove `default`
5. **Listener HTTP:80** → Default action: **Forward to target groups → `LabGroup`**
6. **Create load balancer**

![Load balancer](Assets/LoadBalancer.png)

The load balancer starts in the `Provisioning` state. There's no need to wait for it, continue with the next task.

---

## Task 3: Launch Template and Auto Scaling Group

### 3.1 Launch template

A launch template tells the Auto Scaling group what kind of instance to launch.

| Setting | Value |
|---|---|
| Name | `LabConfig` |
| Auto Scaling guidance | Enabled |
| AMI | **My AMIs → WebServerAMI** |
| Instance type | `t2.micro` |
| Key pair | `vockey` |
| Security group | Existing → **Web Security Group** |
| Detailed CloudWatch monitoring (Advanced details) | **Enable** |

![Launch template](Assets/Launch-template.png)

Detailed monitoring collects metrics every **1 minute** instead of 5, so scaling reacts faster.

### 3.2 Auto Scaling group

**Launch templates → LabConfig → Actions → Create Auto Scaling group**

| Step | Configuration |
|---|---|
| 1. Launch template | Name: `Lab Auto Scaling Group`, template: `LabConfig` |
| 2. Instance launch options | VPC: **Lab VPC**, subnets: **Private Subnet 1** and **Private Subnet 2** |
| 3. Advanced options | **Attach to an existing load balancer** → target group `LabGroup`; enable **group metrics collection within CloudWatch** |
| 4. Group size & scaling | Desired `2`, Min `2`, Max `6`; **Target tracking** policy `LabScalingPolicy`, metric **Average CPU utilization**, target `60` |
| 5. Notifications | Defaults |
| 6. Tags | Key `Name`, Value `Lab Instance` |

![Auto Scaling group](Assets/Auto-Scalling.png)

The group initially shows `Updating capacity` with 0 instances while it launches the desired 2.

**How target tracking works:** it behaves like cruise control. You set the target (60% average CPU) and Auto Scaling adds instances when the average goes above it and removes them when it falls well below.

---

## Task 4: Verify Load Balancing

1. **EC2 → Instances:** two instances named `Lab Instance` should be running
2. **Target Groups → `LabGroup` → Targets:** wait until both are **healthy**
3. **Load Balancers → `LabELB`:** copy the **DNS name** (without "(A Record)") and open it in a new browser tab

The application page loads, which confirms the load balancer received the request, forwarded it to an instance, and returned the response.

![Application served through the load balancer](Assets/test.png)

The page shows the serving instance's **InstanceId** and **Availability Zone**. Refreshing may show a different instance, which is the load balancer distributing requests.

---

## Task 5: Test Auto Scaling

### 5.1 Check the alarms

**CloudWatch → All alarms.** Two alarms are created automatically by the target tracking policy:

| Alarm | Purpose |
|---|---|
| `AlarmHigh` | Fires when CPU is above the target, which triggers scale out |
| `AlarmLow` | Fires when CPU is well below the target, which triggers scale in |

![CloudWatch alarms before the load test](Assets/cloudwatch.png)

Before the load test, `AlarmHigh` is **OK** and `AlarmLow` is **In alarm** because CPU is near 0%. This has no effect since the group is already at its minimum of 2 instances.

> Only if the alarms don't appear after 60 seconds: **EC2 → Auto Scaling Groups → Lab Auto Scaling Group → Automatic scaling → LabScalingPolicy → Edit**, set the target value to `50`, and **Update**.

### 5.2 Generate load

1. Open the application tab and choose **Load Test** next to the AWS logo
2. Keep this tab open, it refreshes automatically to keep CPU high
3. Back in CloudWatch, refresh every minute

Within about 5 minutes `AlarmHigh` should change to **In alarm** (CPU above 60% for more than 3 minutes) and `AlarmLow` to **OK**.

![CloudWatch alarms after starting the load test](Assets/cloudwatch-load-test.png)

After starting the load test, `AlarmLow` returned to **OK** because CPU is no longer near 0%. `AlarmHigh` is still **OK** at this point, since CPU hasn't stayed above the target long enough. Keep refreshing until it changes to **In alarm**.

### 5.3 Confirm scale out

**EC2 → Instances:** more than two `Lab Instance` instances should now be running, launched by Auto Scaling in response to the alarm.

---

## Task 6: Terminate Web Server 1

Web Server 1 was only needed to create the AMI.

1. **EC2 → Instances:** select **Web Server 1** only
2. **Instance state → Terminate instance → Terminate**

Do not terminate any `Lab Instance`.

---

## Submit

Choose **Submit** at the top of the lab instructions, then **Yes**. Check **Submission Report** for any missing points. Finish with **End Lab**.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| Targets stay at 0 | The Auto Scaling group isn't attached to `LabGroup`. Check the group's **Details → Load balancing** and attach it. Health check type shows `EC2` when it isn't attached. |
| Targets are unhealthy | Check the launch template uses **Web Security Group** and the target group health check uses HTTP. Allow a few minutes for startup. |
| DNS name doesn't load | The load balancer may still be `Provisioning`, wait for **Active**. |
| AMI missing in launch template | Wait until the AMI is **Available** (EC2 → AMIs). |
| "Failed to fetch" on the Auto Scaling page | Console glitch. Refresh the page, or check **EC2 → Instances** for `Lab Instance`. |
| `AlarmHigh` stays OK | Keep the Load Test tab open and in the foreground, or lower the target value to `50`. |
| Session expires | Choose **Start Lab** again before the timer reaches 0:00. |

---

## Key Takeaways

- **AMI** → reproducible servers from a known-good image
- **ALB + target group** → one entry point, traffic spread across healthy instances
- **Auto Scaling group** → self-healing and automatic scale out/in between 2 and 6 instances
- **Private subnets** → instances are reachable only through the load balancer
- **CloudWatch alarms** → the signals that drive scaling decisions

---

*Based on the AWS Academy lab "Scale and Load Balance Your Architecture".*
