# Backup
## class Server
- Socket socket
- map<string, ServerThread> threads
- map<string, socket> backups
```python
Server(port):
  socket = new Socket(port)
  if myIp > otherIps: master_loop()
  else: backup_loop()

master_loop():
  while(true):
    msg = socket.receive()
    if (msg.type == SYN and msg.session not in threads):
      # Essa seria a parte que ja temos, só acrescentando o IP do cliente
      client_ip = msg.content
      conn = new Connection(msg.session, socket)
      new_thread = ServerThread(client_ip, conn)
      new_thread.start()
      threads[msg.session] = new_thread
      # Essa parte é nova. A ideia é que os backups saibam quais os clientes conectados:
      for (backup_ip in backups):
        socket.set_host(backup_ip)
        socket.send(IP, client_ip)
    if (msg.type == BACKUP):
      # Pensando bem, enviar o estado pode ficar pra depois na prioridade.
      # Só considerarmos que os backups ligam no início, quando o servidor ainda tá vazio
      # ServerState state = get_server_state()
      # socket.send_state(state)
      backup_ip = msg.content
      backup_socket = Socket(backup_ip, port)
      backups[backup_ip] = backup_socket

backup_loop():
  client_ips = []
  socket.set_host(master_ip)
  socket.send(BACKUP)
  while (true):
    msg = socket.receive()
    if (msg.type == IP):
      client_ips.append(msg.content)
    if (msg.type == UPLOAD):
      receive_file()
```
## class ServerThread
```
receive_upload(): # Esse método existe só teria que acrescentar
  # ... Depois de receber o arquivo
  for(backup in server.backups):
    backup.send(UPLOAD, file.name())
    backup.send_file(file.name())
  # TODO: fazer algo parecido no DELETE
```