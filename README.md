# Regulated Market Simulation

A turn-based model of a simple economy. Sellers set prices, buyers decide what they can afford, and a central bank adjusts inflation to reach its tax revenue target.

**Stack:** C#, .NET 10, NUnit

## How a turn works

1. Sellers produce goods and set prices from production cost, inflation, tax and their margin.
2. Buyers lower their willingness to buy as inflation rises.
3. Sellers publish offers. Buyers cover their basic needs first, then consider luxury goods.
4. Sellers adjust their margins after seeing their sales.
5. The central bank changes inflation, by a limited step, to move towards its revenue target.

## Design

- **Visitor:** `InflationPriceVisitor` updates product prices and `BuyerDecisionVisitor` updates buyer behaviour, so these rules stay outside the domain classes.
- **Observer:** built on .NET's `IObservable` and `IObserver`. The central bank announces inflation changes and sellers announce offers.
- `TurnBasedMarketSimulator` runs the steps of each turn.

## Run the tests

```bash
git clone https://github.com/Styneek/regulated-market-simulation.git
cd regulated-market-simulation
dotnet test RegulatedMarket.slnx
```

Requires the .NET 10 SDK. The project is a library with no user interface; `SimulatorTests.cs` and `StabilityTests.cs` show how to set up and run a market.

University project based on a task by Tomasz Borzyszkowski (see `LICENSE`).
