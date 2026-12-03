# Automação de Desktop com Python e OpenCV

Atividade prática do IFAL Maceió (Prof. Augusto César): um robô que acha o
Bloco de Notas na tela, clica nele, escreve um relatório e fotografa a tela,
com planos B e tecla de emergência (Esc).

## Como rodar

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python teste.py
```

Ordem dos scripts: `01` a `09` (um por cenário) e `10_projeto.py` (robô completo).
Antes do projeto, rode `04_referencia.py` para gerar o `referencia.png`.

## Arquivos

| Arquivo | O que faz |
|---|---|
| `visao.py` | Funções de visão: captura, template matching, espera, multiescala, cor HSV |
| `teste.py` | Confere a instalação e o fator de escala |
| `01_posicao_fixa.py` | Cenário 1: coordenada fixa quebra |
| `02_indicacao.py` | Cenário 1: posição por indicação (F8) |
| `03_teclado.py` | Cenário 2: clicar antes de digitar |
| `04_referencia.py` | Cenário 3: recorta a imagem de referência |
| `05_localizar.py` | Cenário 3: template matching e limiar |
| `06_esperar.py` | Cenário 4: espera com timeout |
| `07_multiescala.py` | Cenário 5: multiescala |
| `08_alvo_verde.py` / `09_localizar_cor.py` | Cenário 6: detecção por cor (HSV) |
| `10_projeto.py` | Projeto final: plano B em cadeia + Esc |

## Perguntas de verificação

1. **Por que uma coordenada fixa falha em outro computador?**
   A coordenada é da tela, não do alvo: ela muda com a janela, a resolução e o computador.
2. **Qual limitação da indicação o OpenCV resolve, e qual traz?**
   Resolve a dependência de uma pessoa a cada execução. Traz a limitação de só achar o alvo se ele estiver visível e parecido com a referência.
3. **O que significa similaridade 0,95? E 0,40?**
   0,95: muito parecido, quase certamente o alvo. 0,40: pouco parecido, provavelmente outra coisa.
4. **Por que clicar no centro e não no canto?**
   O OpenCV devolve o canto superior esquerdo. O centro cai dentro do alvo; um clique no canto pode acertar a borda ou errar.
5. **O texto apareceu dentro do editor de código. O que aconteceu e como evitar?**
   O teclado escreve na janela em foco, e o foco estava no editor de código. Evita-se clicando no alvo antes de digitar.

## Observações da minha execução

- Cenário 1 (o que o robô viu na segunda vez): _preencher_
- Cenário 3 (similaridade com o alvo visível / coberto): _preencher_ / _preencher_
- Teste de robustez do projeto: _preencher_
