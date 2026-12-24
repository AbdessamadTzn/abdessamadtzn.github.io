---
layout: post
title: "MCP and APIs: Different Layers, Not Opposing Standards"
date: 2026-12-24
category: Engineering
description: "How the Model Context Protocol standardizes tool discovery and interaction for AI applications—and why it does not replace the APIs underneath."
tags: [MCP, APIs, agents, LLM engineering]
---

Traditional APIs are designed around explicit software contracts. A client knows which endpoint to call, which parameters to provide, and what response schema to expect. This model works extremely well when the caller is conventional application code.

An AI agent introduces a different interaction pattern. It may need to discover available capabilities, select a tool based on a user's request, interpret the result, and decide what to do next. The challenge is not that APIs have stopped working. It is that every agent application otherwise needs its own conventions for exposing tools to models.

## What an API gives you

An API exposes operations through a defined interface. A REST service might offer endpoints such as:

- `GET /customers/{id}` to retrieve a customer.
- `POST /tickets` to create a support ticket.
- `PATCH /tickets/{id}` to update one.

The application developer integrates these endpoints directly. The contract is explicit, predictable, and suitable for ordinary programmatic workflows.

But if several different AI applications need access to the same capabilities, each integration may need custom tool definitions, parameter descriptions, authentication handling, and result formatting.

## What MCP adds

The Model Context Protocol (MCP) defines a standard way for an AI application to connect to external context and capabilities. An MCP server can expose tools, resources, and prompts through a common protocol.

A client can discover tools and their input schemas, then invoke a selected tool. This creates a reusable integration boundary between an AI application and a system that provides capabilities.

A useful distinction:

- An **API** defines how software can access a service.
- **MCP** defines a standard protocol through which an AI application can discover and use capabilities exposed by a server.

MCP does not make an underlying service magically intelligent. The model still needs descriptions, context, and an orchestration loop to decide when and how to use a tool.

## A support-agent example

Imagine a support assistant that can look up an order, inspect a delivery status, and create a ticket.

Without a shared tool protocol, the agent application may need custom integration code for each service. With MCP, a server can expose tools such as `get_order`, `get_delivery_status`, and `create_ticket`, each with a documented input schema.

The model can be given the available tool descriptions. The application remains responsible for the control loop: sending the conversation and tool definitions to the model, validating the selected call, executing it, returning the result, and deciding whether another model turn is needed.

The protocol standardizes the connection. It does not remove the need for application-level orchestration or authorization.

## MCP often sits on top of APIs

The most useful architecture is usually not “MCP instead of APIs”. An MCP server can call existing REST or GraphQL APIs, query a database, or invoke internal services. It translates those capabilities into a tool interface that an AI client can understand.

That separation is important:

1. The service layer owns business logic and data access.
2. The MCP server exposes selected capabilities through a standard protocol.
3. The AI application discovers tools and manages the model interaction loop.
4. Authorization and validation remain enforced by the relevant systems.

This lets an organization preserve stable service APIs while offering a consistent agent-facing interface.

## Trade-offs and design questions

MCP introduces another component to deploy and maintain. Teams must think about authentication, authorization boundaries, tool descriptions, input validation, timeouts, error handling, and observability.

Tool design matters. A tool should have a clear purpose, constrained inputs, predictable outputs, and an explicit permission model. Exposing a large collection of vague or overly powerful tools can make an agent harder to guide and less safe.

The protocol also does not guarantee that a model will select the correct tool or interpret its output correctly. Tool selection and execution need evaluation, logging, and tests.

## The practical takeaway

MCP and APIs solve related but different problems. APIs remain the service contracts used by software. MCP offers a standardized way for AI applications to discover and invoke capabilities.

For teams building agentic systems, the architectural question is not which standard wins. It is where the boundary should sit, which capabilities should be exposed, and how the entire tool-use loop is secured and evaluated.

Further reading: [the MCP specification](https://modelcontextprotocol.io/specification) and [the reference implementation](https://github.com/modelcontextprotocol).
