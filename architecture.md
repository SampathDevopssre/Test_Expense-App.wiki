1. In my current environment, we use Jenkins as the central CI/CD orchestration layer for application deployments. The application deployment process is separated into two major phases: MAKE and PUSH.

2. First, Jenkins receives deployment parameters such as the product, service, target build, and existing build and performs the required pre-deployment validations.

IMP point: "In our deployment architecture, Jenkins orchestrates a two-phase deployment model where MAKE converts a raw engineering build into a validated, environment-specific deployable artifact, and PUSH distributes that exact artifact across the target hosts in the Primary and DR environments using the copy-host/SSH/rsync mechanism."

Code should describe WHAT the application is. Configuration describes WHERE and HOW the application runs.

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

"How do you deploy safely to production?"
"Our PUSH deployment is controlled using deployment buckets. We don't necessarily expose the new build to all hosts simultaneously. The deployment starts with Bucket 0, which acts as the initial deployment and validation group. We verify that the deployment is working as expected. If Bucket 0 is healthy, we proceed with Bucket 1. If there is a failure, we stop the progression and investigate rather than continuing the deployment. Because MAKE and PUSH are separated, we can reuse the same prepared deployment artifact for a retry or repush instead of rebuilding it."

Don't move forward until you can answer these without looking at notes:

Why is /home/rc/archive/builds/ not directly deployable?
What is the purpose of MAKE?
What is the purpose of PUSH?
Why are Engineering and Ops configurations separated?
What is configuration overlay?
What does configure-deployment do?
Where does the Ops configuration come from?
How does the system decide which Ops configuration applies?
What is the precedence if two configurations contain the same setting?
Where is the final deployable build stored?
Why does your Jenkins wrapper use -nopush?
What does diff-config do?
Why validate certificates before deployment?
What is Roles2dir.cfg responsible for?
What is Bucket 0?
Why don't we immediately deploy everything?
What happens after Bucket 0 succeeds?
What happens if Bucket 0 fails?
Why can PUSH be retried without MAKE?
Where do Terraform and Ansible fit into this architecture?




=======================

Your actual hierarchy is now clearer
                         Jenkins Job DSL
                              │
                              ▼
                  00-DEPLOYMENT-JOBS
                              │
             ┌────────────────┼────────────────┐
             │                │                │
           buyer              s4              gb
             │                │                │
       ┌─────┴─────┐    ┌─────┴─────┐    ┌─────┴─────┐
       ▼           ▼    ▼           ▼    ▼           ▼
    multi-       production      multi- production  ...
    service      deployment      service deployment
       │              │             │          │
       ▼              ▼             ▼          ▼
   jf/multi-       Jenkinsfile   jf/multi-  Jenkinsfile
   service-deploy                service-
                                 deploy


entire system now looks like this:

                    GIT
                     │
                     ▼
             apollo-jenkins
                     │
                     ▼
              Job DSL Script
                     │
              reads products.cfg
                     │
              runs get_services.pl
                     │
                     ▼
          GENERATES JENKINS JOBS
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
 Multi-Service Job       Production Deployment Job
        │                         │
        ▼                         ▼
jf/multi-service-deploy        Jenkinsfile
                                  │
                                  ▼
                              Parameters
                                  │
                                  ▼
                            Deployment scripts
                                  │
                     ┌────────────┴────────────┐
                     ▼                         ▼
                    MAKE                      PUSH
                     │                         │
                     ▼                         ▼
              Deployable build            Copy hosts
                                               │
                                               ▼
                                         Bucket 0
                                               │
                                           validate
                                               │
                                               ▼
                                           Bucket 1
                                               │
                                               ▼
                                         Target hosts