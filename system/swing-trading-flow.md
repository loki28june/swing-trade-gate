# Swing trading system

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 35, "rankSpacing": 45}}}%%
flowchart TB
    subgraph P1["Step 1: Evening scan, after the close"]
        direction LR
        A{"Gate<br/>passes?"} -->|Yes| B("Scan Easy Money +<br/>leading industry stocks")
        B --> D{"Pullback to or undercut<br/>of 10 EMA, tight candles?"}
        D -->|Yes| E("Add to shortlist<br/>Alerts at previous day high")
        A -->|No| X1(["No fresh trades<br/>tomorrow"])
        D -->|No| X2(["Skip stock"])
    end

    subgraph P2["Step 2: Morning check, 8:30 to 9:15"]
        direction LR
        F{"Overnight shock<br/>or bad news?"} -->|No| F1("Ready for the open")
        F -->|Yes| X3(["Stand down"])
    end

    subgraph P3["Step 3: Entry, strong start in first 3 or 5 min"]
        direction LR
        G("All four met?<br/>Opens above previous close<br/>Crosses previous day high<br/>Relative volume ≥ 10%<br/>First candle low holds previous close")
        G -->|"Opened near PDH"| I("Trigger above<br/>previous day high")
        G -->|"Opened well above PDH"| J("Trigger above<br/>first 5-min high")
        I --> K{"Trigger to low<br/>of day ≤ 4%?"}
        J --> K
        K -->|Yes| L("Enter<br/>Stop at low of day")
        G -->|No| X4(["No trade"])
        K -->|No| X5(["Skip: stop<br/>too wide"])
    end

    subgraph P4["Step 4: Manage risk"]
        direction LR
        M("Move stop to breakeven<br/>at +1R or once out of the woods") --> N{"20 EMA crossed<br/>above entry?"}
        N -->|Yes| N1("Start trailing")
        N -->|Stop hit| X6(["Exit"])
    end

    subgraph P5["Step 5: Trail the winner"]
        direction LR
        O("Trail on 20 EMA, closing basis<br/>Close below: that day's low = stop<br/>Next day breaks it: exit") --> Q{"Return<br/>≥ 40%?"}
        Q -->|Yes| R("Trail on 10 EMA<br/>same rule")
        ES("Emergency stop, update daily<br/>A little below the EMA being trailed,<br/>under a nearby daily candle low")
        S("Parabolic override, any time<br/>40% in ≤ 5 trading days<br/>OR close ≥ 20% above 10 EMA") -->|Yes| T("Trail on previous day low<br/>Exit when it breaks")
        O -.- ES
        R -.- ES
    end

    P1 --> P2 --> P3 --> P4 --> P5

    classDef check fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef action fill:#EAF3DE,stroke:#3B6D11,color:#173404
    classDef warn fill:#FAEEDA,stroke:#854F0B,color:#412402
    classDef stop fill:#FCEBEB,stroke:#A32D2D,color:#501313
    classDef safety fill:#EFEFEF,stroke:#5E5E5E,color:#2C2C2C,stroke-dasharray:4 3
    classDef phase fill:transparent,stroke:#9A9A9A,stroke-width:1px
    class A,D,F,K,N,Q check
    class E,L,T action
    class S warn
    class X1,X2,X3,X4,X5,X6 stop
    class ES safety
    class P1,P2,P3,P4,P5 phase
```
