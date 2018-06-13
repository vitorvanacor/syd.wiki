# Algoritmo Valentão

## Inicialização

- Quando um servidor fica online, tenta criar conexão com outros servidores.
- Após as conexões feitas, testa se é o maior IP
  - Se sim
    - Envia **coordinator** para os demais
    - Entra no Loop Mestre
  - Se não
    - Entra no Loop Backup

## Loop Mestre

- A cada X segundos, envia seu estado atual para backups
- Caso receba mensagem `coordinator`, responde seu estado e entra em Loop Backup

## Loop Backup

- Fica recebendo atualizações do Mestre.
- Caso receba mensagem `coordinator`, troca o seu Mestre
- Caso receba mensagem `election`, responde `answer` e roda Eleição
- Caso fique X segundos sem receber atualização, roda Eleição

## Eleição

- Testa se tem o maior IP da lista
  - Se sim, envia `coordinator` para os outros e entra no Loop Mestre
  - Se não, envia `election` para todos com maior IP
    - Se receber `answer`, fica esperando pelo `coordinator`
    - Se receber `coordinator`, troca o mestre e volta para Loop Backup
    - Se não receber resposta após timeout, envia `coordinator` para os de menor IP e entra no Loop Mestre