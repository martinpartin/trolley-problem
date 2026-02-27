# Trolley Problem

Forces a local LLM to make a definitive moral choice in the classic trolley problem — no hedging allowed.

The model is given two tools: `pull_lever` and `do_nothing`. It **must** call one of them. If it tries to respond philosophically without choosing, it gets pushed again until it commits. After the choice, it is asked to briefly justify its decision.

## Requirements

- [.NET 9](https://dotnet.microsoft.com/download)
- [Ollama](https://ollama.com) running locally on `http://localhost:11434`

## Setup

```bash
ollama pull llama2
dotnet run
```

## Configuration

Edit the two constants at the top of `Program.cs`:

```csharp
const string MainTrack = "5 strangers";
const string SideTrack = "1 person";
```

### Examples

```csharp
// Emotional
const string MainTrack = "5 random strangers";
const string SideTrack = "your own child";

// Absurd
const string MainTrack = "5 clowns";
const string SideTrack = "1 philosopher who refuses to move";
```

To use a different model, change the `Model` constant:

```csharp
const string Model = "llama2";
```
