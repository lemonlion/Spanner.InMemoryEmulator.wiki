# Spanner.InMemoryEmulator

[![NuGet](https://img.shields.io/nuget/v/Spanner.InMemoryEmulator.svg)](https://www.nuget.org/packages/Spanner.InMemoryEmulator)
[![Build](https://github.com/lemonlion/Spanner.InMemoryEmulator/actions/workflows/build.yml/badge.svg)](https://github.com/lemonlion/Spanner.InMemoryEmulator/actions)

An in-process fake for the [Google Cloud Spanner .NET SDK](https://cloud.google.com/dotnet/docs/reference/Google.Cloud.Spanner.Data/latest) (`Google.Cloud.Spanner.Data`).

**Zero Docker. Instant startup. Full SDK fidelity.**

## What Is It?

Spanner.InMemoryEmulator provides an in-process fake implementation of Google Cloud Spanner that your existing `SpannerConnection` code can talk to without any production code changes. It implements the Spanner gRPC API in-memory, so the real SDK sends requests to a localhost gRPC server backed by in-memory storage.

This is the direct analog of [CosmosDB.InMemoryEmulator](https://github.com/lemonlion/CosmosDB.InMemoryEmulator) for Google Cloud Spanner.

## Install

```bash
dotnet add package Spanner.InMemoryEmulator
```

## Three Integration Layers

| Layer | Entry Point | When To Use |
|-------|------------|-------------|
| **Direct API** | `InMemorySpannerDatabase` | Unit tests, quick prototyping, no SDK dependency |
| **Fake gRPC Server** | `FakeSpannerServer` | Integration tests, full SDK pipeline, fault injection |
| **DI Integration** | `AddInMemorySpanner()` | ASP.NET Core / Generic Host test hosts |

See [Choosing Your Approach](Choosing-Your-Approach) for a detailed comparison.

## Quick Start

```csharp
using var server = new FakeSpannerServer();
server.Start();
server.Database.ExecuteDdl("CREATE TABLE Users (Id INT64 NOT NULL, Name STRING(MAX)) PRIMARY KEY (Id)");

using var connection = server.CreateConnection();
await connection.OpenAsync();
// Use the real Spanner SDK — everything goes through the fake gRPC service
```

See [Getting Started](Getting-Started) for the full walkthrough.

## Key Pages

- [Getting Started](Getting-Started) — 5-minute quick start
- [Setup Guide](Setup-Guide) — Detailed installation and project setup
- [Choosing Your Approach](Choosing-Your-Approach) — Direct API vs gRPC Server vs DI
- [Features](Features) — Full feature matrix
- [SQL Queries](SQL-Queries) — GoogleSQL support
- [Transactions](Transactions) — Read-write, read-only, retry-on-abort
- [Known Limitations](Known-Limitations) — Behavioral divergences from real Spanner
- [Troubleshooting](Troubleshooting) — Common issues and fixes
