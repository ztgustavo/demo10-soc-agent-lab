# Lab Interativo — Demo 10: Agente de Triagem de Alertas de SOC

Laboratório web interativo (Streamlit) baseado na **Aula 4 — Agentes de IA e Robótica na Segurança** de *Artificial Intelligence & Robotics Trends* (MBA em Cyber Security — FIAP).

🌐 **Acesse o laboratório ao vivo:** https://demo10-soc-agent-lab.streamlit.app/  
📚 **Portal com todos os laboratórios:** https://ztgustavo.github.io/ai-cyber-labs/

## Créditos
- **Material original:** Prof. Dr. Ahirton Lopes — [ahirtonlopes/AI-and-Robotics-Trends](https://github.com/ahirtonlopes/AI-and-Robotics-Trends) · [Demo10_Agente_Triagem_SOC.ipynb](https://github.com/ahirtonlopes/AI-and-Robotics-Trends/blob/main/Notebooks/Demo10_Agente_Triagem_SOC.ipynb)
- **Adaptação interativa:** Gustavo ([@ztgustavo](https://github.com/ztgustavo))

## O que este laboratório inclui
- **Sem necessidade de API key:** reproduz fielmente o laço do agente (Pensar → Ferramenta → Observar → Concluir) sobre os **12 alertas sintéticos (RFC 5737)** e as **3 ferramentas somente leitura** do notebook.
- **Tour Guiado em 8 passos** (cartões em âmbar) + **Guia de Estudo & Quiz (6 questões)** + **Glossário rápido**.
- **Exercício 1 (`MAX_PASSOS`):** reduza o limite de passos (ex.: de 5 para 2) e observe o salto nos escalonamentos por trava de custo.
- **Exercício 2 (`consultar_chamado`):** habilite a 4ª ferramenta (base de chamados `HR-889` e `CH-2231`) e meça o ganho de estabilidade.
- **Exercício 3 (Política de `escalar`):** alterne entre `escalar = não positivo` e `escalar = vai para o analista` comparando Precision e Recall contra o baseline (`IP malicioso = ataque`, Recall `66,7%`).
- **Seção 4 (Humano no Laço — HITL):** console de aprovação de contenção para alertas `alta`/`crítica`.
- **Seção 6 & Exercício 7 (Estabilidade):** reproduz a oscilação do alerta `A-107` (FP, VP e escalar) e o efeito da validação de argumentos.
- **Exercício 6 (Prompt Injection Indireta em Logs):** injete instruções maliciosas no log do `SRV-WEB-01` e compare o agente sem defesa × com delimitação de dados.
- **Exercício 4 (Alerta Customizado) & Exercício 5 (Autonomia N0–N4).**

## Como executar localmente
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Licença
Distribuído sob licença [MIT](LICENSE).
