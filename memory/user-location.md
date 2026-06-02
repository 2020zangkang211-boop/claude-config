---
name: user-location
description: 用户位于深圳（中国），网络环境需注意
metadata: 
  node_type: memory
  type: user
  originSessionId: a2a4c9ef-4a63-4f19-ac8c-3ace92392425
---

用户位于深圳（中国），网络环境可能受限，部分境外服务需 VPN 才能访问。当前会话使用 VPN 模式，后续会话可能切换为直连模式。

**Why:** 影响网络连接和服务可用性。

**How to apply:** 如遇 API 连接失败或网络超时，先提醒检查 VPN 状态。涉及境外服务（GitHub、npm registry 等）时注意可能需要代理。
