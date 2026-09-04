1. In my current environment, we use Jenkins as the central CI/CD orchestration layer for application deployments. The application deployment process is separated into two major phases: MAKE and PUSH.

2. First, Jenkins receives deployment parameters such as the product, service, target build, and existing build and performs the required pre-deployment validations.

IMP point: "In our deployment architecture, Jenkins orchestrates a two-phase deployment model where MAKE converts a raw engineering build into a validated, environment-specific deployable artifact, and PUSH distributes that exact artifact across the target hosts in the Primary and DR environments using the copy-host/SSH/rsync mechanism."
                 ENGINEERING BUILD
                        │
                        ▼
          /home/rc/archive/builds/
                        │
                        │ RAW BUILD
                        ▼
                     MAKE
                        │
          ┌─────────────┴─────────────┐
          │                           │
     Engineering                  Ops Config
       Config                         │
          │                           │
          └─────────────┬─────────────┘
                        ▼
              configure-deployment
                        │
                        ▼
               CONFIG OVERLAY
                        │
                        ▼
              DEPLOYABLE BUILD
                        │
                        ▼
       /home/rc/archive/deployments/
                        │
                        ▼
               Validation attached to deployment HOA for engineering review.
                ├── Config Diff
                └── Cert Validation
                        │
                        ▼
                      PUSH
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
          Primary DC            DR DC
              │                   │
              ▼                   ▼
          Copyhosts / SSH / rsync
              │                   │
              └─────────┬─────────┘
                        ▼
                  Target Hosts
                        │
                        ▼
                 PUSH COMPLETE

                         PUSH
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                BUCKET 0       BUCKET 1
                    │
                    ▼
              Deploy first
                    │
                    ▼
             Health/Validation
                    │
              ┌─────┴─────┐
              ▼           ▼
           SUCCESS       FAIL
              │           │
              ▼           ▼
          Continue      STOP /
              │          Investigate
              ▼
          BUCKET 1
              │
              ▼
          Deploy
              │
              ▼
       Health/Validation
              │
              ▼
         Deployment
          Complete

"Our deployment process is divided into two major phases: MAKE and PUSH.

The engineering build is initially stored under /home/rc/archive/builds/. This is a raw build and is not directly deployable. During MAKE, we copy the build into the deployment archive using rsync and run the deployment configuration process, which combines the engineering configuration with the required operations and environment-specific configuration. This produces a deployable build under /home/rc/archive/deployments/.

Our Jenkins wrapper invokes make-push with the -nopush option, so this phase prepares the deployment without distributing it to the target hosts. After MAKE, we check the return code and generate a configuration diff between the old and new builds. We also perform certificate validation and retain these outputs as deployment evidence.

The second phase is PUSH. PUSH does not rebuild or modify the application artifact; it takes the already prepared deployment from the deployment archive and distributes the required roles, hosts and subdirectories to the target environments. The process uses copy hosts, SSH and rsync to distribute the build to the Primary DC and Secondary DR environments.

The main advantage of separating MAKE and PUSH is reliability and repeatability. If a host or distribution operation fails during PUSH, we can retry or repush the same prepared build rather than rebuilding it. This ensures that the same deployment artifact is consistently distributed across the environment."