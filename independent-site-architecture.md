# THREAD ATLAS 独立站多Agent协同架构

## 架构概览

```mermaid
graph TB
    subgraph "技术运维Agent - 小运"
        A1[质量监控Skill]
        A2[部署Skill]
        A3[WP_site-setup]
        A4[WP_autopilot_monitor]
    end
    
    subgraph "SEO优化Agent - SEO-GEO"
        B1[WP-GEOAEO Skill]
        B2[AI搜索优化]
        B3[结构化数据部署]
    end
    
    subgraph "内容创作Agent"
        C1[WP_CGFactory Skill]
        C2[产品文案]
        C3[博客文章]
        C4[社交媒体内容]
    end
    
    subgraph "数据分析Agent"
        D1[ecommerce-scout]
        D2[amazon-anti-ban-crawler]
        D3[选品分析]
        D4[竞争情报]
    end
    
    %% 核心通信流
    A4 -->|状态监控| B1
    A4 -->|异常告警| C1
    A4 -->|性能数据| D1
    
    D1 -->|选品建议| C1
    D2 -->|竞品分析| B1
    
    C1 -->|内容发布| B1
    B1 -->|SEO优化| C1
    
    %% 外部系统
    E[WordPress独立站]
    F[Telegram通知]
    G[Amazon数据源]
    
    A2 -->|部署| E
    A4 -->|告警| F
    D2 -->|数据抓取| G
```

## 职责分工

```mermaid
flowchart LR
    subgraph "技术运维Agent - 小运"
        direction TB
        T1[项目协调]
        T2[技术保障]
        T3[状态监控]
        T4[部署管理]
    end
    
    subgraph "SEO优化Agent"
        direction TB
        S1[AI搜索可见性]
        S2[结构化数据]
        S3[内容优化]
    end
    
    subgraph "内容创作Agent"
        direction TB
        C1[品牌调性内容]
        C2[文化深度文案]
        C3[社交媒体素材]
    end
    
    subgraph "数据分析Agent"
        direction TB
        D1[选品发现]
        D2[竞品监控]
        D3[市场趋势]
    end
    
    T1 --> S1
    T1 --> C1
    T1 --> D1
    
    D1 -.-> C1
    D2 -.-> S1
    C1 -.-> S1
```

## 数据流向

```mermaid
sequenceDiagram
    participant 小运 as 技术运维Agent
    participant SEO as SEO优化Agent
    participant 内容 as 内容创作Agent
    participant 数据 as 数据分析Agent
    participant WP as WordPress站点
    participant TG as Telegram
    
    小运->>WP: 部署独立站
    小运->>SEO: 触发SEO优化
    小运->>内容: 触发内容创作
    小运->>数据: 触发数据分析
    
    数据->>内容: 选品建议
    数据->>SEO: 竞品关键词
    
    内容->>SEO: 优化内容
    SEO->>WP: 部署结构化数据
    
    小运->>TG: 日常状态报告
    小运->>TG: 异常告警
```

## 技能映射表

| Agent角色 | 核心技能 | 职责描述 |
|-----------|----------|----------|
| 技术运维Agent | WP_site-setup<br>WP_autopilot_monitor | 项目协调、技术保障、状态监控 |
| SEO优化Agent | WP-GEOAEO | AI搜索可见性、结构化数据部署 |
| 内容创作Agent | WP_CGFactory | 品牌调性内容、文化深度文案 |
| 数据分析Agent | ecommerce-scout<br>amazon-anti-ban-crawler | 选品分析、竞争情报收集 |
