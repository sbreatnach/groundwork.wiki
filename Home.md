# Goals

* All-in-one configuration management and orchestration of servers, cloud services and functionality.
* Quick deployments of complex systems.
* Easy migration from existing platforms.
* Vendor-neutral.
* Convention over configuration.
* Easy plugin of new/extended functionality.
* Simple, documented unit and integration testing support.
* Supported on POSIX and Windows platforms.
* Simple customisation - can hook shell commands into the dependency graph that are run locally.
* Visual representation of the dependency graph for cool demo + debugging purposes

# Concepts

## Resources

Everything on the cloud is a resource.

### File Management

* File

### Instances

* Instance
* Disk
* Image

### Web Application

* CDN
* Load Balancer

### Serverless

* Function

### Clusters

* Cluster
* Service
* Task
* Container
* Container Registry

### Notifications

* Endpoint

### Datastore

Some of these are, by their nature, backend-specific.

* KVStore
* PostgreSQL
* MySQL
* Aurora
* Redis
* Memcached
* DynamoDB
* SimpleDB
* CosmosDB
* BigTable

### Network

* IP Address
* Gateway
* VPC
* Subnet
* Firewall
* Firewall Rules
* VPN

### DNS

* DNS Record

### Identity

* User
* Group
* ACL
* Active Directory

### Vault

* Key
* Certificate

### Logging

* Sink
* Source

### Code Version Control

* Repository

### Definition

Every resource has a unique ID, internal and backend.

Every resource has a name, which is not necessarily unique.

Resources should be as abstract as possible to support differing backend implementations.

If necessary, it should be possible to define backend-specific resources.

All resources have one or more properties that can be used when defining other resources. This creates an implicit dependency graph that is automatically generated.

## Tags

All resources have one or more tags.

Users may define as many tags as they choose.

For the backends that support it, a tag may optionally be persisted to a resource.

## Dependencies

All resources may have one or more dependencies.

Explicit dependencies are defined by the user manually as part of the resource definition.

Implicit dependencies are those created by linking to other resources (e.g. having a reference to a notification endpoint) or a dependency determined by a backend (e.g. requiring IAM basic execution policy for Lambda function)

### Dependency Graph

All resources are part of a dependency graph. This graph determines what needs to be created or updated, depending on the choices the user is making for a deployment and the state of the system.

Circular dependencies are allowed, but only if one of the resources can generate the linked unique resource ID independent of resource creation. For example, AWS API Gateway site ID is randomly generated whereas SNS topic ID is deterministic.

## Local Resources

These are a specialisation of a standard resource that define local data.

Designed for running shell commands, a local resource must define all the required inputs and outputs that a standard resource does for the user.

All dependencies must be explicitly specified.

All outputs used by resources dependent on the local resource must be explicitly listed.

## Environment

An Environment is a set of variables that are globally available to all resources.

Every environment has a unique name.

Every deployment has one or more environments, defaulting to the first environment defined or the environment specified in global configuration.

Possible environments: Production, Staging, Global, my_personal_env

All resources have, at a minimum, an Environment tag.

## Regions

All resources are defined in one or more regions.
There can be one or more environments configured in a region.

## Deployment

One or more resources make up a Deployment.

A deployment may also include sub-deployments, which simply group a set of resources together.

Execution of a deployment defaults to checking and creating or updating all resources.

Users may choose a subset of resources to deploy, either by specifically naming them or by specifying tags.

A deployment only updates what has been changed.

A deployment may override some or all environment variables.

User may view the dry run for any deployment.

## Global Configuration

Every project comes with a set of sane defaults, but a user may override the defaults.

The configuration file is in the root of every project.

## Secure Data

Users may create special secure data files that are encrypted with a master password.

Any file in the project may be secured this way - program will automatically detect this by inspecting the file and decrypting.

## State

The state of the system is stored separately to support optimisation of deployments and prevent conflicting redeployments.
State can be stored in one of many backends.
State is stored as secure data since it may contain sensitive data.

## Validation

A project can be validated by inspecting each resource and it's properties and verifying whether it needs a dependency or additional property definitions. For example, a resource with an SNS topic should have IAM capabilities for either subscribing or publishing to the topic.

Validation is optional, in case the user has infrastructure controlled outside the project that handles validation errors.

# Conventions

All projects have the same directory structure for consistency between projects.

Passwords can only be entered from standard input or local file configuration.

# Development Plan

Build support for simplest and free resources to prove the concept, preferably with a way to have dependencies, implicit and explicit.

* AWS SNS + Azure Notification Hub
* AWS Lambdas + Azure Functions
* AWS Autoscaling + Azure Autoscale
* AWS S3 + Azure Storage
* AWS DynamoDB + Azure DocumentDB