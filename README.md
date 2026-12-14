# Automação simples com Python

Pequeno projeto de estudo para automatizar interações com a interface gráfica do Windows usando **Python**, **PyAutoGUI** e **Pyperclip**.

## O que o script faz

O arquivo `automacao.py` executa uma sequência de ações na área de trabalho:

1. Abre o menu Iniciar.
2. Pesquisa e inicia o Chrome.
3. Acessa o YouTube.
4. Clica em uma posição predefinida da tela.
5. Cola o texto `Você Sabia?` e confirma a ação.

O arquivo `pyautogui-position.py` aguarda cinco segundos e imprime a posição atual do mouse, ajudando a identificar coordenadas para automações.

## Tecnologias

- Python
- PyAutoGUI
- Pyperclip
- Time (biblioteca padrão)

## Como executar

Recomendado: Windows com Python instalado.

```bash
pip install pyautogui pyperclip
python automacao.py
```

Para identificar a posição do cursor:

```bash
python pyautogui-position.py
```

## Observações importantes

- As coordenadas de clique são fixas e dependem da resolução, escala e disposição da tela.
- O Chrome precisa estar instalado e disponível no ambiente.
- A automação controla o mouse e o teclado reais. Feche documentos e páginas importantes antes de testar.
- O script é um exercício demonstrativo; revise as coordenadas e ações antes de executá-lo em outro computador.

## Objetivo de aprendizagem

Explorar automação de tarefas repetitivas no desktop e entender como controlar eventos de mouse e teclado com Python.

---
Projeto educacional desenvolvido por Pedro Henrique.
