<div align="center">

<img src="assets/banner.png" alt="wireshark-port-scan" width="100%">

![Wireshark](https://img.shields.io/badge/Wireshark-4A3F4B?style=for-the-badge&labelColor=16131F&logo=wireshark&logoColor=F0D9E4) ![nmap](https://img.shields.io/badge/nmap-4A3F4B?style=for-the-badge&labelColor=16131F&logoColor=F0D9E4) ![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-4A3F4B?style=for-the-badge&labelColor=16131F&logo=ubuntu&logoColor=F0D9E4) ![OPNsense](https://img.shields.io/badge/OPNsense-4A3F4B?style=for-the-badge&labelColor=16131F&logo=opnsense&logoColor=F0D9E4) ![VirtualBox](https://img.shields.io/badge/VirtualBox-4A3F4B?style=for-the-badge&labelColor=16131F&logo=virtualbox&logoColor=F0D9E4)

</div>

## Sobre o projeto

Esse é o primeiro projeto da minha sequência semanal de segurança em cima do meu home lab ([homelab-firewall](https://github.com/isabella18pgdc/homelab-firewall)). A ideia foi capturar tráfego real da minha rede com o tcpdump e depois analisar essas capturas no Wireshark, em vez de só ler sobre como um port scan se parece.

Fiz duas capturas na Ubuntu Server: uma de navegação comum (DNS, HTTP e HTTPS) e outra de um SYN scan do nmap contra o meu próprio firewall. Depois comparei as duas no Wireshark, olhando pacote por pacote a diferença entre uma conexão normal e o padrão de um scan.

Com isso pratiquei captura de tráfego com tcpdump, leitura de pcap no Wireshark, filtros de exibição, follow stream, estatísticas de conversas, e entender na prática como um SYN scan aparece na rede.

## Prints

| | |
|---|---|
| ![Saída do nmap](prints/01-nmap-terminal.png) **Saída do `nmap -sS`** | ![Ping até a Ubuntu](prints/14-ping-ubuntu-ttl63.png) **Ping até a Ubuntu (TTL=63)** |
| ![Contagem de pacotes](prints/13-tcpdump-contagem.png) **Contagem de pacotes do tcpdump** | ![Handshake TCP](prints/02-handshake.png) **Handshake TCP completo** |
| ![Consultas DNS](prints/03-dns.png) **Consultas DNS** | ![Requisição HTTP](prints/04-http.png) **Requisição e resposta HTTP** |
| ![Fluxo HTTP](prints/05-http-stream.png) **Fluxo HTTP completo** | ![Handshake TLS](prints/06-tls.png) **Handshake TLS 1.3 cifrado** |
| ![SNI no Client Hello](prints/07-tls-sni.png) **SNI no Client Hello** | ![SYNs do scan](prints/08-scan-syns.png) **SYNs do scan, um por porta** |
| ![SYN-ACK das portas abertas](prints/09-scan-synack.png) **SYN-ACK das portas abertas** | ![Half-open na porta 80](prints/10-scan-half-open.png) **Half-open na porta 80** |
| ![Conversas TCP do scan](prints/11-scan-conversations.png) **Conversas TCP do scan** | ![Estatísticas Ethernet](prints/12-scan-ethernet.png) **Estatísticas Ethernet do scan** |

## Topologia

```mermaid
graph LR
    WIN["Windows\nhost-only: 192.168.56.1"]
    subgraph FW["OPNsense"]
        LAN["LAN em1\n192.168.56.10/24"]
        OPT1["OPT1 em2\n10.10.10.1/24"]
        WAN["WAN em0\nNAT VirtualBox"]
    end
    UB["Ubuntu Server\nenp0s3: 10.10.10.50/24"]

    WIN -- host-only --> LAN
    OPT1 -- LAB-LAN --> UB
    WAN -- internet --> INT((Internet))

    classDef host fill:#2A2330,stroke:#C1A0AC,color:#F0D9E4
    classDef fw fill:#4A3F4B,stroke:#F0D9E4,color:#F0D9E4
    classDef server fill:#2A2330,stroke:#F0D9E4,color:#F0D9E4
    classDef net fill:#806C79,stroke:#F0D9E4,color:#16131F
    class WIN host
    class LAN,OPT1,WAN fw
    class UB server
    class INT net
    style FW fill:#16131F,stroke:#C1A0AC,color:#F0D9E4
```

| Máquina | Interface | IP | Rede |
|---|---|---|---|
| Windows (host) | adaptador host-only | 192.168.56.1 | host-only |
| OPNsense | LAN (em1) | 192.168.56.10/24 | host-only |
| OPNsense | OPT1 (em2) | 10.10.10.1/24 | LAB-LAN |
| OPNsense | WAN (em0) | NAT do VirtualBox | internet |
| Ubuntu Server | enp0s3 | 10.10.10.50/24 | LAB-LAN |

## Tecnologias utilizadas

**Captura e análise**
- tcpdump
- Wireshark 4.6.9

**Scan e geração de tráfego**
- nmap 7.98
- ping, dig, curl

**Ambiente**
- OPNsense 26.7 (firewall)
- Ubuntu Server 26.04 LTS
- VirtualBox

**Acesso e transferência**
- SSH
- SCP

## O que o projeto faz

- Guarda as duas capturas brutas em [`pcaps/`](pcaps/): `captura-normal.pcap` (68 pacotes) e `captura-scan.pcap` (2016 pacotes).
- Reúne em [`guia-de-filtros.md`](guia-de-filtros.md) todos os filtros de captura e de exibição que usei no Wireshark, com o que cada um mostra.
- Documenta, com prints, a diferença entre o handshake TCP normal e o padrão half-open de um SYN scan.
- Mostra onde o conteúdo de uma conexão fica visível em texto claro (DNS, HTTP, SNI do TLS) e onde fica cifrado (payload do HTTPS).

## O que aprendi

- Precisei da rota temporária no Windows porque o host-only e a LAB-LAN são redes separadas pelo firewall; o TTL=63 (em vez de 64) foi a prova visual de que o tráfego realmente passou por um salto a mais, o OPNsense.
- Vendo os dois SYNs lado a lado deu pra entender a diferença entre uma conexão normal e um scan: o do nmap tem porta de origem fixa e janela bem menor (Win=1024 contra Win=64240 do curl), e o RST que fecha a conexão na porta aberta é disparado pelo próprio sistema da Ubuntu, não pelo nmap.
- Mesmo com o conteúdo do HTTPS cifrado, o nome do site continua visível em texto claro no SNI do Client Hello, o que mostra que TLS esconde o conteúdo mas não esconde qual site está sendo acessado.

## Próximos passos

O próximo projeto da sequência é detectar esse mesmo SYN scan automaticamente, usando um IDS como o Suricata.

## Autora

Feito por **Isabella Pinheiro Galuski da Cruz** · [LinkedIn](https://www.linkedin.com/in/isabella-pinheiro-cruz/)
