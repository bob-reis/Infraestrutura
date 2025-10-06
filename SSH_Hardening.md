
# Hardering SSH

---

## 1. Introdução

SSH é a coluna vertebral do trabalho remoto em Unix/Linux. É o protocolo que te salva num fim de semana, que permite atualizações a distância, mas também é o reflexo das nossas escolhas: senhas fracas, permissões à toa, portas abertas ao vento.

Proteger o SSH não é apenas editar um arquivo, é escolhas conscientes sobre confiança, risco e custo. Cada opção que segue tem um *porquê*. Leia isso como se fosse um diálogo com o servidor.

---

## 2. Os Princípios (antes da prática)

1. **Menos privilégios, mais controle.** Usuários não precisam ser root; sudo é o ritual.
2. **Autenticação forte vence conveniência.** Chaves e 2FA são a nova gentileza.
3. **Reduza superfície de ataque.** Feche serviços, limite portas, restrinja usuários.
4. **Detecção é tão importante quanto prevenção.** Logs, IDS/IPS, alertas, saiba quando alguém tenta abrir a porta.

---

## 3. Configurações Essenciais — O que mudar e por quê

> As linhas abaixo são pequenas sentenças que mudam o destino de uma máquina.

### 3.1 Backup primeiro
```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bkp
```
*Porque arrependimento é caro; backup é barato.*

### 3.2 Porta: mover-se no escuro, não viver nele
```text
Port 59595
```
*Mudar a porta reduz barulho automático de scanners. Não é proteção absoluta — é higiene.*

### 3.3 Proibir login root
```text
PermitRootLogin no
```
*Root direto é confiança sem freio; remova-a.*

### 3.4 Autenticação por chaves (e preferir chaves)
```text
PasswordAuthentication no
PubkeyAuthentication yes
```
*Senhas envelhecem, chaves não — desde que bem guardadas.*

### 3.5 Two-Factor Authentication (2FA)
Use PAM com Google Authenticator para transformar a chave num ritual em duas etapas.  
*Porque algo que você tem + algo que você sabe = muito menos azar.*

### 3.6 Limitar tentativas e tempo
```text
MaxAuthTries 3
LoginGraceTime 20
```
*Quantos empurrões a porta aceita antes de trancar? Defina esse número.*

### 3.7 Desative agentes e X11 quando desnecessários
```text
AllowAgentForwarding no
X11Forwarding no
PermitUserEnvironment no
```
*Cada conveniência tem custo — e o atacante gosta dessas mordomias.*

---

## 4. Túnel: utilidade que vira arma

SSH permite tunelamento: local, remoto, dinâmico (SOCKS). Útil para admins; perigoso quando usado para pivoteamento.

Exemplo (SOCKS):
```bash
ssh -D 8080 -C usuario@servidor
```
*Pense: uma ponte que leva tráfego. Se você não controla quem passa, controlará o estrago depois.*

---

## 5. Ataques que precisam de silêncio (e como evitá‑los)

- **Força bruta / dicionário** — Mitigação: Fail2Ban, senhas robustas, 2FA.
- **Enumeração de usuários (CVE-2018-15473)** — Mitigação: atualizar OpenSSH; monitorar padrões de resposta.
- **Terrapin (CVE-2023-48795)** — Mitigação: bloquear algoritmos inseguros; atualizar; testar com scanners.

Pequeno trecho técnico (bloqueio de algoritmos fracos):
```text
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com
MACs hmac-sha2-512,hmac-sha2-256
KexAlgorithms curve25519-sha256@libssh.org
```
*Escolha algoritmos modernos — e mantenha a lista curada.*

---

## 6. Monitoramento e resposta — o que fazer quando algo acontece

1. **Log é o seu diário.** Examine `/var/log/auth.log` ou `journalctl -u ssh`.
2. **Automatize respostas.** Fail2Ban para bloqueios; Suricata para detecção de padrões.
3. **Playbook de incidente simples:**
   - Identifique IPs suspeitos.
   - Bloqueie temporariamente via firewall.
   - Colete logs e timelines.
   - Reforce chaves/credenciais comprometidas.
   - Restaure e rode post-mortem.

---

## 7. O elemento humano

Boa configuração falha quando a pessoa recua. Treine quem acessa: rotinas de revogação de chaves, rotação periódica, controles de acesso baseados em função. Segurança é técnica *e* hábito.

---

## 8. Checklist rápido (para fechar o livro)

- [ ] Sistema atualizado
- [ ] `sshd_config` com backup
- [ ] `PermitRootLogin no`
- [ ] `PasswordAuthentication no`
- [ ] Chaves `ed25519`/`ecdsa`
- [ ] 2FA ativo
- [ ] Fail2Ban ou similar
- [ ] Logs centralizados e IDS/IPS
- [ ] Match blocks para permitir forwarding só quando necessário

---

## 9. Conclusão — uma página final

Endurecer SSH é um ato de amor técnico: você coloca barreiras, testa, observa e repete. Não existe perfeição absoluta — existe evolução contínua. Trate seu servidor como algo que você deixaria aos cuidados de um filho: com chaves fortes, regras claras e um adulto olhando.
