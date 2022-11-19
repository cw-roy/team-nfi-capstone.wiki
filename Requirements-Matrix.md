Component | Basic Requirements | Advanced Ideas
-- | -- | --
Infrastructure | Created via a Cloud Formation Template or Terraform | CFT stack has outputs for accessing services CFT stack created via ansible playbook
Application data | MySQL and Wordpress data is stored external from running container on the host | MySQL and Wordpress persistent data is stored on dedicated EBS volumes
PyBlog client | Show latest blog post, Upload a blog post, Unittest coverage > 80%, Dockerized (docker run pyblog read) | Additional features: Add comment to blog post, Edit existing post, Search for post by keywords
CI/CD | Pipeline that deploys wordpress to production CI Pipeline for testing pyblog and building its Docker image | Create a pipeline to provision  and configure Staging and Prod servers from scratch pyblog docker image versioning strategy (:v1, :v2, etc) for "cutting a release"
Development Process | Code is peer reviewed before merge All Code is stored in a centralized Git repo |
Application Monitoring | Wordpress health Request health | Monitoring agent(s) deployed via Ansible Wordpress logs to Splunk (consider Splunk Universal Forwarder)
Infrastructure Monitoring | Basic Bamboo and Server metrics tracked | Monitoring agents deployed via Ansible
