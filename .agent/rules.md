# Agent Rules — knoxing45-hue/Analyst

1. **Zero Secret Leakage**: Never commit or output API keys, Personal Access Tokens, or private key blocks.
2. **Single-Step Concurrency**: Execute repository mutations sequentially (`1/1`) and honor GitHub rate-limit headers.
3. **Clean Structure**: Keep root documentation consolidated into `README.md` and agent metadata inside `.agent/`.
4. **Actionable Reviews**: Code reviews must inspect real source lines and include exact file paths, line numbers, and fixes.
