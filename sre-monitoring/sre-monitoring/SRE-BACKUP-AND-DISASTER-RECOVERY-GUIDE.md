# SRE Backup and Disaster Recovery Guide

## 1. Introduction

Backup and Disaster Recovery (DR) are important SRE practices used to protect applications, infrastructure, and business data from failures.

The objectives are:
- Prevent permanent data loss.
- Restore applications after failures.
- Reduce service downtime.
- Protect critical business information.
- Validate recovery procedures regularly.

## 2. What is Backup?

A backup is a copy of important data that can be used to restore information after accidental deletion, corruption, or infrastructure failure.

Examples:
- Application configuration files.
- Database backups.
- Kubernetes manifests.
- Terraform configuration.
- Persistent application data.
- Monitoring configuration.

## 3. Types of Backups

| Backup type | Description |
|---|---|
| Full backup | Copies all selected data |
| Incremental backup | Copies changes since the previous backup |
| Differential backup | Copies changes since the last full backup |
| Snapshot | Captures the state of a supported storage resource at a point in time |

## 4. What is Disaster Recovery?

Disaster Recovery is the process of restoring services and data after a major disruption.

Possible disaster scenarios:
- Availability Zone failure.
- Accidental data deletion.
- Database corruption.
- Application deployment failure.
- Infrastructure failure.
- Security incident.

## 5. RTO and RPO

### RTO – Recovery Time Objective

RTO is the maximum acceptable time to restore a service after disruption.

Example:

RTO = 2 hours.

The recovery objective is to restore the service within two hours.

### RPO – Recovery Point Objective

RPO is the maximum acceptable amount of data loss measured in time.

Example:

RPO = 15 minutes.

The recovery objective is to restore data with no more than 15 minutes of data loss.

### Difference

| Term | Meaning |
|---|---|
| RTO | How quickly service must be restored |
| RPO | How much data loss is acceptable |

## 6. AWS Backup Concepts

AWS provides multiple services and features for backup and recovery.

### Amazon S3

S3 provides object storage for backup files and other data.

Important features:
- Versioning.
- Lifecycle policies.
- Encryption.
- Access policies.
- Replication.

### S3 Versioning

Versioning keeps multiple versions of an object, helping recover from accidental overwrites or deletions.

### S3 Lifecycle Policies

Lifecycle rules can transition objects to lower-cost storage classes or expire objects according to retention requirements.

### Encryption

Protect backup data using appropriate encryption controls, including AWS-managed or customer-managed KMS keys.

### Backup Security

- Apply least-privilege IAM permissions.
- Restrict public access.
- Enable encryption.
- Protect backup deletion permissions.
- Maintain separate recovery copies where appropriate.
- Monitor backup failures.

## 7. Kubernetes Backup Concepts

Kubernetes applications may depend on:
- Deployment manifests.
- ConfigMaps.
- Secrets.
- Persistent Volumes.
- Persistent Volume Claims.
- Stateful application data.

### Save Kubernetes resources

PowerShell:

```powershell
kubectl get deployments -A -o yaml > deployments-backup.yaml
kubectl get services -A -o yaml > services-backup.yaml
kubectl get configmaps -A -o yaml > configmaps-backup.yaml
```

Important: These commands export resource definitions, not the actual contents of Persistent Volumes. Exported manifests may contain sensitive information and must be protected.

### Check Persistent Volume Claims

```powershell
kubectl get pvc -A
```

### Check Persistent Volumes

```powershell
kubectl get pv
```

### Restore a Kubernetes resource

```powershell
kubectl apply -f deployments-backup.yaml
```

Restore only after reviewing the manifest, namespace, dependencies, and compatibility with the target cluster.

## 8. Database Backup Fundamentals

Database backups require database-specific procedures.

Common approaches:
- Logical backups.
- Physical backups.
- Automated snapshots.
- Point-in-time recovery, when supported.

Important considerations:
- Backup frequency.
- Retention period.
- Encryption.
- Consistency.
- Restore testing.
- Access permissions.

A successful backup job does not prove that the database can be restored. Always test restoration.

## 9. Disaster Recovery Strategies

| Strategy | Description |
|---|---|
| Backup and restore | Restore resources from backup when needed |
| Pilot light | Keep essential core infrastructure ready |
| Warm standby | Maintain a smaller running recovery environment |
| Multi-site active/active | Operate across multiple environments simultaneously |

More advanced strategies generally increase infrastructure complexity and cost.

## 10. Example Disaster Recovery Plan

### Scenario: Application infrastructure failure

**Objective:** Restore the application using a recovery environment.

Procedure:

1. Declare and assess the incident.
2. Identify the affected infrastructure.
3. Verify the latest valid backups.
4. Prepare the recovery environment.
5. Restore required data.
6. Deploy application configuration.
7. Validate application health.
8. Verify data consistency.
9. Switch traffic when safe.
10. Communicate recovery status.

This is an example procedure, not a completed recovery exercise.

## 11. Backup Verification Checklist

- [ ] Backup jobs completed successfully.
- [ ] Backup files are accessible.
- [ ] Encryption is enabled.
- [ ] Retention policy is configured.
- [ ] Backup access is restricted.
- [ ] Recovery copies are protected.
- [ ] Restore procedure is documented.
- [ ] Restore test is completed.
- [ ] Recovery results are recorded.

## 12. Sample Recovery Test Report

**Test ID:** DR-TEST-001

**Scenario:** Application recovery from backup.

**Expected result:** Application restored and responding successfully.

**Test steps:**
1. Identify the selected backup.
2. Prepare an isolated recovery environment.
3. Restore the required resources.
4. Start the application.
5. Run health checks.
6. Verify recovered data.

**Actual result:** [Record the result after performing the test.]

**RTO achieved:** [Record actual duration.]

**RPO achieved:** [Record actual recovery point.]

**Evidence:** [Add logs, screenshots, and test records.]

## 13. Disaster Recovery Best Practices

1. Define RTO and RPO based on business requirements.
2. Automate backup operations.
3. Encrypt backup data.
4. Restrict backup access.
5. Keep recovery copies protected from accidental deletion.
6. Test restoration regularly.
7. Document recovery procedures.
8. Monitor backup failures.
9. Review retention requirements.
10. Update the DR plan after infrastructure changes.

## 14. Interview Questions

### Q1. What is backup?
A copy of data maintained for recovery after loss or corruption.

### Q2. What is Disaster Recovery?
The process of restoring services and data after a major disruption.

### Q3. What is RTO?
The maximum acceptable time to restore a service.

### Q4. What is RPO?
The maximum acceptable data loss measured in time.

### Q5. What is the difference between backup and snapshot?
A backup is a recoverable copy of selected data. A snapshot captures the state of a supported resource at a point in time. Their retention and recovery characteristics depend on the service.

### Q6. Why is restore testing important?
It verifies that backups are usable and recovery procedures work as expected.

### Q7. How do you protect backups?
Use encryption, restricted access, retention controls, monitoring, and protected recovery copies.

### Q8. What is a warm standby?
A partially running recovery environment that can be scaled or activated during a disaster.

### Q9. What is point-in-time recovery?
A recovery capability that restores a database to a specific point in time, when supported.

### Q10. What should an SRE do during a disaster?
Assess impact, coordinate recovery, restore critical services, validate data, communicate status, and document lessons learned.

## 15. Project Documentation Status

This document provides backup and disaster recovery concepts, example commands, and recovery templates.

AWS backups, Kubernetes data backups, and disaster recovery tests must be implemented and verified before they are marked as completed.

**End of SRE Backup and Disaster Recovery Guide**
