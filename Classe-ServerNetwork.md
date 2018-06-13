# Classe ServerNetwork extende Thread

## Atributos

```c++
list<string> otherServers;
map<string,Connection*> onlineServers;
```

## Métodos

```c++
void run() {
  list <string> otherServers = read("servers.txt");
  foreach (otherServers, string server) {
    Connection* connection = new Connection();
    if (connection->connect(server)) {
      onlineServers[server] = connection;
    } else {
      delete connection;
    }
  }

  mainloop();
}

void mainloop() {
  while(true) {
    receive_connection();
  }
}
```