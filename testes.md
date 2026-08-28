# Lúcido — Documentação dos testes (bateria, pesos, limiares e parada antecipada)

Atualizado em 27/08/2026. Fontes completas em `revisao_2026-08-26/01_literatura.md` e `PROGRESSO.md`
("Revisão científica completa").

## Princípio
O Lúcido não mede álcool. Ele compara o desempenho de AGORA com o SEU padrão sóbrio (baseline
pessoal: mediana e dispersão robusta de ≥5 calibrações, casadas por período do dia — corte 17h),
e responde "está no seu padrão / um pouco fora / muito fora". Nunca "apto a dirigir", nunca BAC.

## Os testes (ordem de execução)
| # | Teste | O que mede | Duração | Peso | Evidência |
|---|---|---|---|---|---|
| 1 | **Reação (go/no-go)** | TR mediano + erros de comissão (inibição) | ~40 s | 0,30 (erros 0,16; TR 0,14) | Meta-análise 2023: g≈0,41–0,43 para inibição; inibição desenvolve pouca tolerância (Fillmore 2010); TR do go/no-go tem a melhor confiabilidade intrassujeito em uso repetido (.71–.76) |
| 2 | **Atenção dividida** | erro de rastreio (Lissajous) + alvos periféricos perdidos | 30 s | 0,38 (erro 0,22; perdidos 0,16) | ÚNICA medida prejudicada já em 0,02% (Jongen 2014); "mais afetada em BAC baixo" (NHTSA, Moskowitz & Fiorentino, 112 estudos) |
| 3 | **Vigilância (PVT)** | TR médio + lapsos (>500 ms, omissões, antecipações); 45 s na bateria, 30 s na triagem | 45 s | 0,12 (TR 0,08; lapsos 0,04) | Dinges & Powell 1985; sensível a 0,03–0,05% e ao sono; validado em smartphone em 30–90 s (Sleep 2021; BRM 2016). Jongen 2014 recomenda DAT + PVT como triagem |
| 4 | **Equilíbrio** (CoreMotion) | RMS da aceleração corporal, olhos abertos | 3 s + 20 s | 0,20 | Maior tamanho de efeito ≥0,05% (Jongen); 65% dos estudos prejudicados >0,04%, 100% em 0,08% (NHTSA); marcha/sway em smartphone 89–92% de acurácia (Suffoletto 2020; Aiello & Agu). Cego abaixo de 0,05%. Mantido por decisão do dono (26/08) |
| 6 | **Cores (Stroop)** | só o TR global | ~30 s | 0 | Interferência NÃO muda nem em 0,08% (Psychopharmacology 2021) e tem ICC baixíssimo (Hedge 2018) → por isso só TR e peso mínimo; candidato a sair |
| 5 | **Ritmo (tapping)** | variabilidade do intervalo | ~20 s | 0,03 | Álcool aumenta variabilidade do timer central mesmo em dose baixa (2008); NHTSA: "utilidade questionável" |
| 7 | **Memória (digit span reverso)** | maior sequência invertida | ~40 s | 0 | Sem prejuízo em dose moderada → fora do escore; só registro |

Pesos somam 1,0. Z de cada métrica = (valor − mediana) / dispersão robusta (MAD com piso).
Composto = média ponderada dos z direcionais (positivo = pior).

## Limiares
- Bateria completa: **< 0,9 verde · 0,9–1,8 amarelo · ≥ 1,8 vermelho** (provisórios; recalibrar com dados rotulados).
- **Triagem (~55 s): Atenção dividida 20 s + PVT 30 s** (27/08; Jongen 2014). Pesos 0,40 erro / 0,20
  perdidos / 0,25 TR do PVT / 0,15 lapsos; corte z < 0,5; dispersão ×1,5; nunca bloqueia; reprovou →
  bateria. Sem baseline de PVT (sessões antigas), só a atenção dividida conta.
- **Zona amarela ao fim da bateria: repete a Atenção dividida e usa a média dos dois blocos**
  (confiabilidade de ocasião de testes breves 0,41–0,53, Sliwinski 2018).
- **Reteste surpresa**: quando um verde libera por ≥35 min, um reteste é sorteado 20–40 min depois;
  10 min sem verde → a liberação acaba (Vogel-Sprott: quebra o reforço que ensina tolerância).

## Parada antecipada (por que não fazer os cinco toda vez)
Base: teste sequencial de razão de probabilidades (Wald, 1945, SPRT) e triagem adaptativa em
avaliação cognitiva — decidir depois de cada item se a evidência acumulada já cruzou uma
fronteira de aceitação ou de rejeição; só o caso ambíguo continua. Regras do Lúcido
(`SequentialPolicy`):
1. Ordem por sensibilidade × rapidez: Reação → Atenção dividida → Vigilância → Equilíbrio → Ritmo → Cores → Memória.
2. Após cada teste, escore parcial com pesos renormalizados pela cobertura (`evaluatePartial`).
3. Só pode parar com cobertura ≥ 0,65 de peso (Reação + Atenção dividida = 0,68 → ~1 min).
4. Fronteiras com cobertura parcial são MAIS conservadoras que as finais: **parar verde se z < 0,45**;
   **parar vermelho se z ≥ 2,3**; entre os dois, continua (Vigilância → 0,80; Equilíbrio → 0,97; e assim por diante).
5. Bateria completa usa os limiares finais (0,9 / 1,8). Calibração sempre faz todos os testes.
6. Cada sessão grava `testsDone` — a estatística sabe quantos testes cada veredito precisou.

Efeito esperado: a maioria dos checks sóbrios termina em 2 testes (~70 s); um check claramente
alterado também. Só a zona cinzenta faz 3–6 testes. Os limiares 0,45/2,3 são provisórios: com
sessões rotuladas (diário "bebi" + bafômetro) eles viram curvas ROC e são recalibrados.

## Baseline deslizante com correção de prática (27/08) — `SlidingBaseline`
- Sessões elegíveis: calibração ou veredito verde, **rotuladas sóbrias** (sem registro de bebida
  nas 12 h anteriores). Por métrica, só sessões em que aquele teste foi feito (parada antecipada).
- Janela: **últimas 15** elegíveis, preferindo o mesmo período do dia (corte 17h) com ≥3.
- **Curva de prática** por métrica: y = a + b·ln(k), k = nº da sessão entre TODAS (a prática
  acontece em toda sessão). Ajustada com ≥8 pontos; abaixo disso, mediana/MAD como antes.
- z = (valor − esperado na sessão atual) / MAD dos resíduos (com o mesmo piso da versão fixa).
  Assim, "parar de melhorar" aparece como resíduo positivo — o baseline fixo diria "melhor que a
  calibração" (teste `testPracticeCorrectionMakesRegressionVisible`).
- Gate: continua exigindo 5 calibrações para existir baseline. Referências: Chelune (RCI com efeito
  de prática), Duff 2012, Bartels 2010, Hinton-Bayre.

## Riscos conhecidos (abertos)
Efeito de prática — MITIGADO pelo baseline deslizante + curva de prática (validar com dados); confiabilidade de ocasião
0,41–0,53 (média de 2 blocos no amarelo pendente); tolerância aprendida (Vogel-Sprott; reteste
surpresa pendente); zona 0,04–0,05% indetectável; bebedor crônico com baseline rebaixado.
