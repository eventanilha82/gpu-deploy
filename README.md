## Deploy de LLMs e WhisperX (pt-br)

### Visão geral
- Namespace único `llm` com Deployments/Services para GPT-OSS 20B, GPT-OSS 120B e WhisperX.
- Ingress NGINX expõe `/gpt20`, `/gpt120` e `/whisper` via HTTPS.
- Secret `hf-token` fornece `HF_TOKEN` para os modelos GPT.
- Volumes de cache são `emptyDir` (efêmeros); troque por PVC se precisar persistir downloads.

### Pré-requisitos
- Cluster Kubernetes com Ingress NGINX e GPUs NVIDIA com `RuntimeClass` nvidia.
- Certificado TLS criado como `llm-tls` no namespace `llm`.
- Token Hugging Face válido.
- Imagem do WhisperX atualizada no manifest, se ainda estiver placeholder.

### O que cada parametrização faz
- `HF_TOKEN` (Secret): necessário para baixar os pesos `openai/gpt-oss-*` no Hugging Face; sem ele o pod não sobe o modelo.
- GPT-OSS args nos Deployments:
  - `--tensor-parallel-size`: 120B usa 4 GPUs; 20B usa 1 GPU.
  - `--gpu-memory-utilization`: 0.90 (120B) e 0.95 (20B) para usar a maior parte da GPU.
  - `--max-num-batched-tokens`, `--stream-interval`, `--max-cudagraph-capture-size`: ajustes de throughput/latência do vLLM.
  - `--async-scheduling`, `--tool-call-parser=openai`, `--enable-auto-tool-choice`: modos de execução e compatibilidade OpenAI.
- Recursos e réplicas:
  - GPT-OSS 120B: replicas=1, requests/limits 4 GPUs, CPU/mem altos (16/64 Gi requests; 24/96 Gi limits). Altere se o cluster suportar mais réplicas.
  - GPT-OSS 20B: replicas=1, requests/limits 1 GPU, CPU/mem moderados (8/32 Gi requests; 12/48 Gi limits).
  - WhisperX: replicas=3, requests/limits 1 GPU (4/16 Gi requests; 8/24 Gi limits). Ajuste réplicas conforme demanda e capacidade de GPU.
- Probes:
  - GPT-OSS: readiness e liveness via TCP 8000 (evita tráfego antes do modelo carregar; reinicia em travas).
  - WhisperX: readiness/liveness HTTP em `/healthz` porta 9000.
- Ingress NGINX:
- `ssl-redirect: "true"` força HTTPS; configure `llm-tls`.
- Timeouts altos e buffering off para streaming LLM/ASR.
- `keepalive` e `upstream-keepalive` ajustados para conexões longas.
- `proxy-body-size` e buffers ampliados para uploads grandes (WhisperX).
- Se precisar regex/rewrite (ex.: remover prefixos), ajuste `pathType`, `use-regex` e `rewrite-target` no Ingress.
- Garanta que o Service do WhisperX está no mesmo namespace do Ingress (`llm`), ou crie um Ingress separado se mudar de namespace.

### Passo a passo (aplicação)
1) Ajuste placeholders:
   - `ingress.yaml`: substitua `llm.example.com` pelo seu domínio e confirme o segredo `llm-tls`.
   - `namespace-secret.yaml`: substitua `SEU_TOKEN_AQUI` pelo token real.
   - `deployment-whisperx.yaml`: verifique/atualize a imagem (`image:`).
2) Crie namespace e secret:  
   `kubectl apply -f namespace-secret.yaml`
3) Aplique GPT-OSS 20B:  
   `kubectl apply -f deployment-gpt20b.yaml -f service-gpt20b.yaml`
4) Aplique GPT-OSS 120B:  
   `kubectl apply -f deployment-gpt120b.yaml -f service.gpt120b.yaml`
5) Aplique WhisperX:  
   `kubectl apply -f deployment-whisperx.yaml -f service-whisperx.yaml`
6) Aplique o Ingress:  
   `kubectl apply -f ingress.yaml`
7) Verifique status:  
   `kubectl -n llm get deploy,svc,ingress,pods`

### Observações
- Probes já configuradas; aguarde readiness antes de testar.
- Se quiser cache persistente, substitua `emptyDir` por PVC nos manifests.
- Escala: replicas definidas diretamente nos Deployments (120B=1, 20B=1, WhisperX=3). Se preferir autoescalar, configure um HPA com métricas de CPU/mem (e possivelmente GPU via DCGM/metrics-server) por aplicação.

---

## LLMs and WhisperX Deploy (en)

### Overview
- Single namespace `llm` with Deployments/Services for GPT-OSS 20B, GPT-OSS 120B, and WhisperX.
- NGINX Ingress exposes `/gpt20`, `/gpt120`, and `/whisper` over HTTPS.
- `hf-token` Secret provides `HF_TOKEN` for GPT models.
- Cache volumes use `emptyDir` (ephemeral); swap to PVC if persistence is needed.

### Prerequisites
- Kubernetes cluster with NGINX Ingress and NVIDIA GPUs with `RuntimeClass` nvidia.
- TLS certificate created as `llm-tls` in namespace `llm`.
- Valid Hugging Face token.
- WhisperX image set correctly if the manifest still has a placeholder.

### What each parameter does
- `HF_TOKEN` (Secret): required to pull `openai/gpt-oss-*` weights from Hugging Face; without it the model won’t load.
- GPT-OSS args in Deployments:
  - `--tensor-parallel-size`: 120B uses 4 GPUs; 20B uses 1 GPU.
  - `--gpu-memory-utilization`: 0.90 (120B) and 0.95 (20B) to maximize GPU usage safely.
  - `--max-num-batched-tokens`, `--stream-interval`, `--max-cudagraph-capture-size`: throughput/latency tuning for vLLM.
  - `--async-scheduling`, `--tool-call-parser=openai`, `--enable-auto-tool-choice`: execution and OpenAI compatibility modes.
- Resources and replicas:
  - GPT-OSS 120B: replicas=1, requests/limits 4 GPUs, high CPU/mem (16/64 Gi requests; 24/96 Gi limits). Increase replicas only if the cluster has capacity.
  - GPT-OSS 20B: replicas=1, requests/limits 1 GPU, moderate CPU/mem (8/32 Gi requests; 12/48 Gi limits).
  - WhisperX: replicas=3, requests/limits 1 GPU (4/16 Gi requests; 8/24 Gi limits). Scale replicas based on demand/GPU availability.
- Probes:
  - GPT-OSS: readiness/liveness via TCP 8000 (avoid traffic before model load; restart on hangs).
  - WhisperX: readiness/liveness HTTP at `/healthz` on port 9000.
- NGINX Ingress:
- `ssl-redirect: "true"` enforces HTTPS; ensure `llm-tls` exists.
- Long timeouts and buffering off for LLM/ASR streaming.
- `keepalive` and `upstream-keepalive` tuned for long-lived connections.
- `proxy-body-size` and buffers increased for large uploads (WhisperX).
- If you need regex/rewrite (e.g., strip prefixes), set `pathType`, `use-regex`, and `rewrite-target` on the Ingress.
- Ensure the WhisperX Service resides in the same namespace as the Ingress (`llm`), or create a separate Ingress if you split namespaces.

### Step-by-step (apply)
1) Update placeholders:
   - `ingress.yaml`: replace `llm.example.com` with your domain and confirm `llm-tls` secret.
   - `namespace-secret.yaml`: replace `SEU_TOKEN_AQUI` with the real token.
   - `deployment-whisperx.yaml`: verify/update the `image:`.
2) Create namespace and secret:  
   `kubectl apply -f namespace-secret.yaml`
3) Apply GPT-OSS 20B:  
   `kubectl apply -f deployment-gpt20b.yaml -f service-gpt20b.yaml`
4) Apply GPT-OSS 120B:  
   `kubectl apply -f deployment-gpt120b.yaml -f service.gpt120b.yaml`
5) Apply WhisperX:  
   `kubectl apply -f deployment-whisperx.yaml -f service-whisperx.yaml`
6) Apply Ingress:  
   `kubectl apply -f ingress.yaml`
7) Check status:  
   `kubectl -n llm get deploy,svc,ingress,pods`

### Notes
- Probes are configured; wait for readiness before testing.
- For persistent cache, replace `emptyDir` with PVC in the manifests.
- Scaling: replicas are set on the Deployments (120B=1, 20B=1, WhisperX=3). If you want autoscaling, create an HPA per app with CPU/memory metrics (and GPU-aware metrics via DCGM/metrics-server if available).
