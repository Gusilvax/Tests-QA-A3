# A3 — Garantia da Qualidade de Software · Grupo 5 · Automation Exercise

Suíte de testes automatizados (Selenium + pytest) dos **5 fluxos** do site https://automationexercise.com,
com geração automática do **relatório (Word/PDF)** e dos **slides** a partir dos resultados reais.

## ⚠️ Leia antes: o que ainda falta o grupo fazer
Este projeto foi escrito **sem poder rodar o navegador** (ambiente sem internet). Por isso:
1. **Nenhum resultado foi inventado.** O relatório e os slides saem com "Pendente" até a suíte rodar de verdade.
2. Os seletores seguem a estrutura conhecida do site (atributos `data-qa`), mas **o primeiro run pode exigir
   ajustes**. Se um teste sair **bloqueado**, o problema costuma ser um seletor em `pages/` — corrija lá.
3. Teste **reprovado** é candidato a defeito: **repita o cenário manualmente** para confirmar antes de entregar.
4. Todos do grupo devem conseguir **explicar o código** (regra do A3) e **conferir a declaração de uso de IA**.

## Como rodar
```bash
python -m pip install -r requirements.txt     # Windows: python -m pip ...
python verificar_ambiente.py                  # deve terminar com: AMBIENTE OK
python rodar_testes.py                        # roda os 10 testes, salva evidências e gera relatório + slides
```
Opções: `--headless` (sem abrir o Chrome), `--sem-docs` (só testes), ou um arquivo/teste específico:
`python3 -m pytest -v tests/test_fluxo2_busca.py`. Requer Google Chrome instalado e internet.

Saídas: `evidencias/` (prints, `resultado_pytest.txt`, `resultados.json`) e `saida/`
(`Relatorio_A3_Grupo_5_Automation_Exercise.docx` e `.pdf`, `Slides_A3_Grupo_5_Automation_Exercise.pptx`).
Para gerar só os documentos de novo: `python3 gerar_relatorio.py` e `python3 gerar_slides.py`.

## Os 5 fluxos e 10 casos
| Fluxo | Casos | Arquivo |
|---|---|---|
| 1. Cadastro, login e exclusão | CT01 cadastro válido · CT02 e-mail repetido · CT03 senha errada · CT08 excluir conta | `tests/test_fluxo1_conta.py` |
| 2. Busca | CT04 busca de produto | `tests/test_fluxo2_busca.py` |
| 3. Carrinho | CT05 quantidade 0/1/999 · CT06 dois produtos | `tests/test_fluxo3_carrinho.py` |
| 4. Checkout | CT09 revisão do pedido (**sem pagar**) | `tests/test_fluxo4_checkout.py` |
| 5. Contato | CT07 sem e-mail · CT10 dados válidos | `tests/test_fluxo5_contato.py` |

O roteiro exige no mínimo 5 testes automatizados; aqui são 10 (todos os casos do relatório).

## Como o código funciona (para explicar na apresentação)
- `casos.py`: **fonte única** dos casos (ID, passos, esperado, severidade, impacto ético). Testes, relatório e slides leem daqui.
- `conftest.py`: abre o Chrome (`driver`), cria dados fictícios (`usuario`), cria/exclui conta (`conta`), tira um print por caso
  e grava `resultados.json`. Classifica cada teste:
  - **aprovado**: comportamento esperado;
  - **reprovado**: o teste viu um comportamento diferente do esperado (falha de `assert`);
  - **bloqueado**: o teste não conseguiu observar nada (timeout, seletor, site fora do ar) — **não é defeito confirmado e não conta como aprovado**.
- `pages/`: Page Objects. O teste diz *o que* fazer; a página sabe *como* (seletores ficam só aqui).
- `dados.py`: dados fictícios, e-mail único por execução (`@example.com`). A conta criada é **excluída ao final**.
- `gerar_relatorio.py` / `gerar_slides.py`: preenchem tabelas de resultado, defeitos (um por caso reprovado), métricas
  (% aprovados, cobertura dos critérios, defeitos por fluxo), impacto ético e prints.

## Decisões e limites (honestidade)
- Só o site do case; sem teste de carga; **nenhum pagamento** é feito (CT09 para antes de "Place Order").
- Anúncios do site são bloqueados **apenas no navegador do teste** (`--com-anuncios` desliga isso); há também um clique via
  JavaScript como último recurso se algo cobrir um botão.
- A severidade dos defeitos é **sugestão automática**; o grupo deve confirmar. As normas citadas (LGPD/CDC) são pontos a verificar, não parecer jurídico.
- Declaração de IA: a IA escreveu o código e os textos-base; **não executou os testes** nem produziu resultados.

## Checklist de entrega (roteiro A3)
- [ ] `python3 rodar_testes.py` executado no computador do grupo; `evidencias/` com prints
- [ ] Reprovados repetidos manualmente; bloqueados investigados (ajustar `pages/`) e reexecutados
- [ ] Relatório em **PDF**, 8 a 12 páginas (`saida/`); revisar textos e a declaração de IA
- [ ] Pasta do projeto em zip (ou GitHub) — o professor vai rodar na máquina dele
- [ ] Slides + vídeo curto da execução (plano B) para 02/12; ensaiar: 2 + 3 + 2 + 3 min
