# Rejeição de limites inválidos para geração KV

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `kv-options-invalid-limits`
- **Purpose:** Testar as guardas de entrada de CachedGenerationOptions para limite de tokens, temperatura e TopK.
- **What it checks:** Exige ArgumentOutOfRangeException para MaxNewTokens 0, Temperature 0 e TopK -1.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/IKvCachedTextGenerator.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/IKvCachedTextGenerator.cs)

## Test evidence

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/KvCacheContractTests.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/KvCacheContractTests.cs)

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: kv-options-invalid-limits` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && dotnet test tests/OpenClaw.LLM.Tests/OpenClaw.Llm.Tests.csproj --filter 'FullyQualifiedName~CachedGenerationOptions_RejectsInvalidLimits'
```

## Limitations

- Requer .NET SDK 10 e restore dos pacotes do projeto.
- A compilação da suíte é atualmente bloqueada pela declaração C# inválida em InferenceTests.cs.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
