# Comparativo de Desempenho: Llama 3.2 (3B) vs. Gemma 3 (4B) em CPU

O **Llama 3.2 3B (`llama3.2:3b`)** é a opção **mais leve e rápida** para rodar exclusivamente em CPU (sem placa de vídeo dedicada), enquanto o **Gemma 3 4B (`gemma3:4b`)** é **mais eficiente em inteligência e precisão**, exigindo um pouco mais de memória e processamento.

Como o processamento em CPU depende diretamente da largura de banda da memória RAM, o menor número de parâmetros do Llama 3.2 garante uma vantagem significativa na velocidade de geração de texto (tokens por segundo).

---

## Comparativo Técnico (Quantização Padrão Q4_K_M)

| Característica | Llama 3.2 (`3b`) | Gemma 3 (`4b`) |
| :--- | :--- | :--- |
| **Parâmetros** | ~3,2 bilhões | ~4,3 bilhões |
| **Tamanho do arquivo** | ~2,0 GB | ~3,3 GB |
| **Uso mínimo de RAM** | ~4 GB livres | ~6 GB livres |
| **Velocidade na CPU** | **Mais rápido** (~25% a 35% a mais de tokens/s) | Moderado |
| **Janela de Contexto** | 128k tokens | 128k tokens |
| **Capacidades Extras** | Apenas texto | **Multimodal** (aceita imagens) |
| **Qualidade em Português** | Boa, mas com ocasionais deslizes gramaticais | **Superior**, com respostas mais naturais |

---

## Qual escolher para o seu cenário?

### Escolha o `llama3.2:3b` se:
* O seu computador tem **8 GB de RAM** no total (onde o sistema operacional já consome cerca de metade).
* Você prioriza **velocidade de resposta imediata** para tarefas simples, como resumos rápidos, formatação de textos, extração de dados ou autocompletar código.
* Você precisa rodar o modelo em segundo plano sem comprometer o desempenho de outras aplicações.

### Escolha o `gemma3:4b` se:
* Você tem **16 GB de RAM** ou mais disponíveis.
* A qualidade do raciocínio lógico, programação ou fluência em português é mais importante do que esperar alguns segundos extras pela resposta.
* Você precisa analisar imagens localmente (o Gemma 3 4B possui suporte nativo a visão computacional, recurso ausente no Llama 3.2 3B).

---

## Dica para extrair mais desempenho sem GPU

Independentemente da escolha, a velocidade na CPU é limitada pelo tamanho do contexto ativo. Ao rodar via Ollama, evite carregar documentos muito extensos se tiver pouca memória RAM disponível, pois o cache de contexto (*KV Cache*) cresce rapidamente e pode forçar o sistema a utilizar memória virtual em disco (*swap*), derrubando drasticamente a velocidade de resposta.
