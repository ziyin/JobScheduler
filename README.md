## 📘 Scheduling in .NET 8.0 — Hangfire & Quartz.NET with SQL Server Persistence
This document provides an overview of implementing two widely-used scheduling frameworks in .net core 8.0
```
1. Hangfire
2. Quartz.NET

Both solutions are configured to use Microsoft SQL Server for persistence and support multi-node clustering for distributed execution.
```
## 🔹Hangfire
### Hangfire is a background processing framework designed for simplicity and reliability.
```
It automatically handles:
1. Background jobs
2. Delayed jobs
3. Recurring jobs
4. Retry logic
5. Dashboard monitoring
```
### Persistence
```
When configured with SQL Server, Hangfire stores its metadata, job queues, server information and execution history in database tables, and tables are created automatically.
```
### Clustering
```
Hangfire supports clustering out of the box, as long as multiple nodes point to the same database.
```
## 🔹 Quartz.NET
### Quartz.NET is a more advanced and feature-rich scheduling framework.
```
It supports:
1. Complex cron expressions
2. Calendar exclusions
3. High-precision triggers
4. Durable jobs
5. Listeners
```
### Persistence
```
Unlike Hangfire, Quartz does not create its tables automatically.SQL scripts must be executed manually.
```
[quartznet database table schema github](https://github.com/quartznet/quartznet/tree/main/database/tables)
### Clustering
```
Quartz supports clustering through its ADO.NET JobStore.
```