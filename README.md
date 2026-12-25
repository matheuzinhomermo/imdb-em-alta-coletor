# Coletor do IMDb em alta

Programa que roda no PC (Windows) e coleta, uma vez por dia, a divisão de notas de 1 a 10 e a data de estreia dos títulos que o robô do **IMDb em alta** pede. Ele manda o resultado para o repositório do site, que lê esses dados na atualização seguinte.

## Instalar ou reinstalar

Abra o PowerShell e cole:

```
irm https://raw.githubusercontent.com/matheuzinhomermo/imdb-em-alta-coletor/main/instalar.ps1 | iex
```

Se já existe uma chave guardada (`%USERPROFILE%\imdb-coletor\token.txt`), o instalador reaproveita. Senão, ele pede uma chave do GitHub com permissão de escrita só no repositório do site.

## Como funciona

- Roda às 9h e quando o PC liga (Agendador de Tarefas do Windows).
- Antes de coletar, baixa a versão mais nova do `coletor.py` deste repositório, então mudanças chegam sozinhas.
- A lista do que coletar vem do arquivo `coleta.json`, que o robô do site gera todo dia.
- A chave fica só no PC; este repositório não guarda nenhuma senha.
