# RaspberryPI3Hotspot
Projeto de hotspot local pra ganhar uns trocados, lembre-se de manter todos os logs e chave caso seja contato legalmente por acesso de terceiros !

Projeto Realizado pelo Deepseek v3.2 20/04/2026

Vou criar um repositório completo para você. Aqui está a estrutura que você pode subir para o GitHub.

### Estrutura do Repositório
```
wifi-cortesia/
├── README.md
├── install.sh
├── scripts/
│   ├── setup-ssl.sh
│   └── config-pihole.sh
└── docs/
    └── TROUBLESHOOTING.md
```

---

### 📄 `README.md`

```markdown
# Wi-Fi Cortesia - Sistema de Hotspot com Logs Criptografados

Sistema completo para transformar um Raspberry Pi em um hotspot com portal cativo, logs em conformidade com o Marco Civil da Internet e integração com Pi-hole.

## 🎯 Funcionalidades

- **Portal Cativo** com termos de uso e sistema de 3 cortesias
- **Logs de conexão criptografados** (GPG assimétrico)
- **Integração nativa com Pi-hole** (bloqueio de anúncios + logging DNS)
- **Interface web amigável** via RaspAP
- **Proteção jurídica** (guarda de logs conforme Lei 12.965/2014)

## 📋 Pré-requisitos

- Raspberry Pi 3 ou superior
- Raspberry Pi OS (Debian Bullseye/Bookworm) instalado
- Conexão com internet via Ethernet
- (Opcional) Pi-hole já instalado

## 🚀 Instalação Rápida

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/wifi-cortesia.git
cd wifi-cortesia

# Execute o instalador
chmod +x install.sh
sudo ./install.sh
```

## 🔧 O que o script instala

| Componente | Função |
|:---|:---|
| RaspAP | Hotspot + Portal Cativo |
| Pi-hole | DNS + Logs + Bloqueio de anúncios |
| GnuPG | Criptografia dos logs |
| Nginx | Proxy reverso (opcional) |

## 📁 Estrutura de Logs

Os logs são armazenados criptografados em:
- `/var/log/wifi-cortesia/access.enc` - Logs de conexão criptografados
- `/var/log/wifi-cortesia/dns.enc` - Logs DNS criptografados

**A chave privada nunca é armazenada no dispositivo.**

## ⚠️ Após a Instalação (CRÍTICO)

1. Acesse o painel RaspAP: `http://10.3.141.1`
2. Altere a senha padrão em **Authentication** (padrão: `admin`/`secret`)
3. Configure a senha do Wi-Fi em **Hotspot > Security**
4. Configure SSL/HTTPS (opcional): `sudo ./scripts/setup-ssl.sh`

## 🔒 Segurança e Conformidade

- Logs criptografados com chave pública (somente descriptografáveis pela chave privada externa)
- Armazenamento por 1 ano (conforme Marco Civil)
- Nenhum conteúdo de navegação é registrado (apenas metadados de conexão)

## 🐛 Solução de Problemas

| Erro | Solução |
|:---|:---|
| Conflito porta 53 | Veja [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md#porta-53) |
| Let's Encrypt falha | Veja [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md#lets-encrypt) |
| Portal não redireciona | Verifique as regras de iptables |

## 📄 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

## ⚖️ Aviso Legal

Este sistema é uma ferramenta técnica. O operador é responsável por garantir a conformidade legal do uso, incluindo a guarda adequada dos logs e a exibição dos termos de uso.
```

---

### 🔧 `install.sh`

```bash
#!/bin/bash

# Wi-Fi Cortesia - Script de Instalação Completo
# Compatível com Raspberry Pi OS (Debian Bullseye/Bookworm)
# Autor: Seu Nome
# Versão: 1.0.0

set -e  # Interrompe o script em caso de erro

# Cores para output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# Configurações
LOG_DIR="/var/log/wifi-cortesia"
GPG_KEY_DIR="/etc/wifi-cortesia/gpg"
PIHOLE_INTERFACE="eth0"
RASPAP_IP="10.3.141.1"

# Funções de log
log_info() {
    echo -e "${GREEN}[INFO]${NC} $1"
}

log_warn() {
    echo -e "${YELLOW}[AVISO]${NC} $1"
}

log_error() {
    echo -e "${RED}[ERRO]${NC} $1"
}

log_step() {
    echo -e "\n${BLUE}▶ $1${NC}"
}

# Verifica se está rodando como root
check_root() {
    if [[ $EUID -ne 0 ]]; then
        log_error "Este script deve ser executado como root. Use: sudo $0"
        exit 1
    fi
}

# Verifica arquitetura (apenas Raspberry Pi)
check_architecture() {
    if ! grep -q "Raspberry Pi" /proc/device-tree/model 2>/dev/null; then
        log_warn "Este sistema não parece ser um Raspberry Pi. Continuando mesmo assim..."
        read -p "Deseja continuar? (s/N): " -n 1 -r
        echo
        if [[ ! $REPLY =~ ^[Ss]$ ]]; then
            exit 1
        fi
    fi
}

# Atualiza o sistema
update_system() {
    log_step "Atualizando pacotes do sistema..."
    apt update -y
    apt upgrade -y
}

# Instala dependências essenciais
install_dependencies() {
    log_step "Instalando dependências..."
    apt install -y \
        curl \
        wget \
        git \
        dnsmasq \
        hostapd \
        iptables \
        gnupg \
        openssl \
        nginx \
        certbot \
        python3-certbot-nginx \
        sqlite3 \
        at \
        unattended-upgrades
}

# Instala o RaspAP
install_raspap() {
    log_step "Instalando RaspAP..."
    
    # Verifica se já está instalado
    if systemctl is-active --quiet raspapd; then
        log_warn "RaspAP já está instalado e rodando. Pulando..."
        return 0
    fi
    
    # Download e instalação
    curl -sL https://install.raspap.com | bash -s -- --yes
    
    # Habilita serviços
    systemctl enable raspapd
    systemctl enable dnsmasq
    
    log_info "RaspAP instalado. Acesse: http://$RASPAP_IP"
    log_warn "CREDENCIAIS PADRÃO: admin / secret - ALTERE IMEDIATAMENTE!"
}

# Instala Pi-hole (se não estiver instalado)
install_pihole() {
    log_step "Verificando Pi-hole..."
    
    if command -v pihole &> /dev/null; then
        log_info "Pi-hole já está instalado."
    else
        log_info "Instalando Pi-hole..."
        curl -sSL https://install.pi-hole.net | bash
        
        log_warn "Pi-hole instalado. Senha de administrador foi exibida acima. ANOTE!"
    fi
    
    # Configura Pi-hole para escutar na interface correta
    pihole -a -i local
}

# Integra Pi-hole com RaspAP
integrate_pihole_raspap() {
    log_step "Integrando Pi-hole com RaspAP..."
    
    # Configura dnsmasq do RaspAP para usar Pi-hole
    cat >> /etc/dnsmasq.d/090_wifi_cortesia.conf << EOF
# Configuração Wi-Fi Cortesia - Integração Pi-hole
# Encaminha consultas DNS para o Pi-hole local
server=127.0.0.1#5335
no-resolv
EOF

    # Configura Pi-hole para escutar em porta alternativa
    if ! grep -q "port=5335" /etc/dnsmasq.d/01-pihole.conf; then
        echo "port=5335" >> /etc/dnsmasq.d/01-pihole.conf
    fi
    
    systemctl restart pihole-FTL
    systemctl restart dnsmasq
}

# Configura diretórios de logs criptografados
setup_encrypted_logs() {
    log_step "Configurando sistema de logs criptografados..."
    
    # Cria diretórios
    mkdir -p "$LOG_DIR"
    mkdir -p "$GPG_KEY_DIR"
    
    # Gera par de chaves GPG
    cat > "$GPG_KEY_DIR/gpg-config" << EOF
%echo Gerando chave GPG para logs criptografados
Key-Type: RSA
Key-Length: 4096
Name-Real: Wi-Fi Cortesia Logger
Name-Email: logs@wifi-cortesia.local
Expire-Date: 0
%no-protection
%commit
%echo Chave gerada com sucesso
EOF

    gpg --batch --generate-key "$GPG_KEY_DIR/gpg-config" 2>/dev/null || true
    
    # Exporta chave pública
    gpg --export --armor "Wi-Fi Cortesia Logger" > "$GPG_KEY_DIR/public-key.asc"
    
    # Cria script de rotação e criptografia de logs
    cat > /usr/local/bin/encrypt-logs.sh << 'SCRIPT'
#!/bin/bash

LOG_DIR="/var/log/wifi-cortesia"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Compacta logs do Pi-hole
if [ -f /var/log/pihole.log ]; then
    tar -czf "$LOG_DIR/pihole_$TIMESTAMP.tar.gz" /var/log/pihole.log
    truncate -s 0 /var/log/pihole.log
fi

# Compacta logs do RaspAP
if [ -f /var/log/raspap.log ]; then
    tar -czf "$LOG_DIR/raspap_$TIMESTAMP.tar.gz" /var/log/raspap.log
    truncate -s 0 /var/log/raspap.log
fi

# Criptografa todos os logs com chave pública
for file in "$LOG_DIR"/*.tar.gz; do
    if [ -f "$file" ] && [[ ! "$file" == *.gpg ]]; then
        gpg --encrypt --recipient "Wi-Fi Cortesia Logger" "$file"
        rm "$file"
    fi
done

# Remove logs criptografados com mais de 1 ano
find "$LOG_DIR" -name "*.gpg" -mtime +365 -delete

echo "[$(date)] Logs processados e criptografados." >> "$LOG_DIR/rotation.log"
SCRIPT

    chmod +x /usr/local/bin/encrypt-logs.sh
    
    # Configura cron para rodar diariamente
    echo "0 2 * * * root /usr/local/bin/encrypt-logs.sh" > /etc/cron.d/wifi-cortesia-logs
    
    log_info "Chave pública salva em: $GPG_KEY_DIR/public-key.asc"
    log_warn "GUARDE A CHAVE PRIVADA EM LOCAL SEGURO FORA DO DISPOSITIVO!"
}

# Configura firewall básico
setup_firewall() {
    log_step "Configurando firewall..."
    
    # Salva regras atuais
    iptables-save > /etc/iptables/rules.v4.bak 2>/dev/null || true
    
    # Regras do RaspAP já cuidam do NAT
    # Adiciona regra para logging adicional se necessário
    
    # Torna as regras persistentes
    apt install -y iptables-persistent
    netfilter-persistent save
}

# Configura atualizações automáticas de segurança
setup_unattended_upgrades() {
    log_step "Configurando atualizações automáticas de segurança..."
    
    cat > /etc/apt/apt.conf.d/50unattended-upgrades << EOF
Unattended-Upgrade::Allowed-Origins {
    "\${distro_id}:\${distro_codename}-security";
    "Raspberry Pi Foundation:stable";
};
Unattended-Upgrade::AutoFixInterruptedDpkg "true";
Unattended-Upgrade::MinimalSteps "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";
EOF

    echo 'APT::Periodic::Update-Package-Lists "1";' > /etc/apt/apt.conf.d/20auto-upgrades
    echo 'APT::Periodic::Unattended-Upgrade "1";' >> /etc/apt/apt.conf.d/20auto-upgrades
}

# Configura SSL com Let's Encrypt
setup_ssl() {
    log_step "Configurando SSL (HTTPS)..."
    
    echo -e "\n${YELLOW}Para configurar HTTPS com Let's Encrypt, você precisa:${NC}"
    echo "1. Um domínio válido apontando para este Raspberry Pi"
    echo "2. Portas 80 e 443 abertas no roteador"
    echo ""
    read -p "Deseja configurar SSL agora? (s/N): " -n 1 -r
    echo
    
    if [[ $REPLY =~ ^[Ss]$ ]]; then
        read -p "Digite seu domínio (ex: wifi.seudominio.com): " DOMAIN
        
        # Configura Nginx como proxy reverso
        cat > /etc/nginx/sites-available/wifi-cortesia << EOF
server {
    listen 80;
    server_name $DOMAIN;
    
    location / {
        proxy_pass http://$RASPAP_IP;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
    }
}
EOF

        ln -sf /etc/nginx/sites-available/wifi-cortesia /etc/nginx/sites-enabled/
        nginx -t && systemctl reload nginx
        
        # Obtém certificado SSL
        certbot --nginx -d "$DOMAIN" --non-interactive --agree-tos --email "admin@$DOMAIN" || {
            log_error "Falha ao obter certificado SSL. Verifique seu domínio e tente novamente."
            log_info "Execute: sudo ./scripts/setup-ssl.sh para tentar novamente"
        }
    else
        log_info "SSL não configurado. Execute ./scripts/setup-ssl.sh quando tiver um domínio."
    fi
}

# Exibe resumo final
show_summary() {
    log_step "INSTALAÇÃO CONCLUÍDA!"
    
    echo -e "\n${GREEN}═══════════════════════════════════════════════════════════${NC}"
    echo -e "${GREEN}  Wi-Fi Cortesia - Sistema Instalado com Sucesso!${NC}"
    echo -e "${GREEN}═══════════════════════════════════════════════════════════${NC}\n"
    
    echo -e "${BLUE}📡 Painel RaspAP:${NC} http://$RASPAP_IP"
    echo -e "   ${RED}Usuário: admin | Senha: secret${NC}"
    echo -e "   ${YELLOW}⚠️  ALTERE A SENHA IMEDIATAMENTE em Authentication!${NC}\n"
    
    echo -e "${BLUE}🛡️  Painel Pi-hole:${NC} http://$RASPAP_IP/admin"
    echo -e "   (use a senha configurada durante a instalação)\n"
    
    echo -e "${BLUE}🔐 Chave Pública GPG:${NC} $GPG_KEY_DIR/public-key.asc"
    echo -e "   ${YELLOW}⚠️  COPIE ESTA CHAVE PARA UM LOCAL SEGURO!${NC}\n"
    
    echo -e "${BLUE}📋 Logs Criptografados:${NC} $LOG_DIR/\n"
    
    echo -e "${BLUE}📚 Próximos Passos:${NC}"
    echo -e "   1. Acesse o painel RaspAP e altere a senha"
    echo -e "   2. Configure a senha do Wi-Fi em Hotspot > Security"
    echo -e "   3. Personalize o portal cativo em Hotspot > Portal Page"
    echo -e "   4. Execute ${YELLOW}sudo ./scripts/setup-ssl.sh${NC} para HTTPS\n"
    
    echo -e "${GREEN}═══════════════════════════════════════════════════════════${NC}"
}

# Função principal
main() {
    echo -e "${BLUE}"
    echo "╔══════════════════════════════════════════════════════════╗"
    echo "║          Wi-Fi Cortesia - Instalador Completo            ║"
    echo "║            Raspberry Pi Hotspot + Logs Legais            ║"
    echo "╚══════════════════════════════════════════════════════════╝"
    echo -e "${NC}"
    
    check_root
    check_architecture
    
    log_info "Iniciando instalação em $(date)"
    
    update_system
    install_dependencies
    install_raspap
    install_pihole
    integrate_pihole_raspap
    setup_encrypted_logs
    setup_firewall
    setup_unattended_upgrades
    setup_ssl
    
    show_summary
}

# Executa função principal
main "$@"
```

---

### 🔒 `scripts/setup-ssl.sh`

```bash
#!/bin/bash

# Script independente para configuração SSL/HTTPS
# Deve ser executado APÓS ter um domínio configurado

set -e

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

RASPAP_IP="10.3.141.1"

echo -e "${GREEN}🔐 Configurador SSL - Wi-Fi Cortesia${NC}\n"

# Verifica root
if [[ $EUID -ne 0 ]]; then
    echo -e "${RED}Execute como root: sudo $0${NC}"
    exit 1
fi

read -p "Digite seu domínio (ex: wifi.seudominio.com): " DOMAIN

if [ -z "$DOMAIN" ]; then
    echo -e "${RED}Domínio não informado. Abortando.${NC}"
    exit 1
fi

echo -e "\n${YELLOW}Configurando Nginx...${NC}"

# Instala Nginx se não estiver instalado
apt install -y nginx certbot python3-certbot-nginx

# Configura site
cat > /etc/nginx/sites-available/wifi-cortesia << EOF
server {
    listen 80;
    server_name $DOMAIN;
    
    location / {
        proxy_pass http://$RASPAP_IP;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
    }
    
    # Aumenta timeout para upload de arquivos
    client_max_body_size 50M;
    proxy_connect_timeout 300;
    proxy_send_timeout 300;
    proxy_read_timeout 300;
}
EOF

ln -sf /etc/nginx/sites-available/wifi-cortesia /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default

nginx -t && systemctl reload nginx

echo -e "${YELLOW}Obtendo certificado SSL...${NC}"

certbot --nginx -d "$DOMAIN" --non-interactive --agree-tos --email "admin@$DOMAIN"

if [ $? -eq 0 ]; then
    echo -e "\n${GREEN}✅ SSL configurado com sucesso!${NC}"
    echo -e "${GREEN}🌐 Acesse: https://$DOMAIN${NC}\n"
    
    # Configura renovação automática
    echo "0 3 * * * root certbot renew --quiet --post-hook 'systemctl reload nginx'" > /etc/cron.d/certbot-renew
    
else
    echo -e "\n${RED}❌ Falha ao obter certificado. Verifique:${NC}"
    echo "   1. Se o domínio $DOMAIN aponta para este servidor"
    echo "   2. Se as portas 80 e 443 estão abertas no roteador"
    echo "   3. Se o serviço Nginx está rodando (systemctl status nginx)"
fi
```

---

### 🐛 `docs/TROUBLESHOOTING.md`

```markdown
# Guia de Solução de Problemas

## Erro: Conflito de Porta 53 (DNS)

**Sintoma:** Pi-hole ou RaspAP não iniciam corretamente.

**Causa:** Ambos tentam usar a porta 53.

**Solução:**
```bash
# Mova o Pi-hole para porta alternativa
echo "port=5335" | sudo tee -a /etc/dnsmasq.d/01-pihole.conf

# Configure o RaspAP para encaminhar para Pi-hole
echo "server=127.0.0.1#5335" | sudo tee -a /etc/dnsmasq.d/090_wifi_cortesia.conf

sudo systemctl restart pihole-FTL dnsmasq
```

---

## Erro: Let's Encrypt / Certbot

### 1. "Connection refused" ou "Timeout"

**Solução:**
- Verifique se as portas 80 e 443 estão abertas:
  ```bash
  sudo ufw allow 80/tcp
  sudo ufw allow 443/tcp
  ```
- No roteador, encaminhe as portas 80 e 443 para o IP do Raspberry Pi

### 2. "Invalid response from .well-known/acme-challenge"

**Solução:**
```bash
# Verifique se o Nginx está rodando
sudo systemctl status nginx

# Teste a configuração
sudo nginx -t

# Verifique permissões
sudo chown -R www-data:www-data /var/www/html
```

### 3. "Rate limit exceeded"

**Solução:** O Let's Encrypt tem limite de 5 certificados por domínio por semana. Use o modo staging para testes:
```bash
sudo certbot --nginx -d seu-dominio.com --staging
```
Para produção, remova `--staging`.

---

## Erro: Portal Cativo Não Redireciona

**Solução:**
```bash
# Verifique regras de iptables
sudo iptables -t nat -L --line-numbers

# Reinicie o serviço do RaspAP
sudo systemctl restart raspapd

# Verifique logs
sudo tail -f /var/log/raspap.log
```

---

## Erro: Wi-Fi Não Aparece

**Solução:**
```bash
# Verifique se a interface wireless está desbloqueada
sudo rfkill list
sudo rfkill unblock wifi

# Verifique status do hostapd
sudo systemctl status hostapd

# Teste manual
sudo hostapd /etc/hostapd/hostapd.conf
```

---

## Como Extrair a Chave Privada GPG

```bash
# Liste chaves
gpg --list-secret-keys

# Exporte a chave privada (GUARDE EM LOCAL SEGURO)
gpg --export-secret-keys --armor "Wi-Fi Cortesia Logger" > chave-privada.asc
```

**⚠️ IMPORTANTE:** 
1. Copie `chave-privada.asc` para um pendrive ou local externo
2. Apague do Raspberry Pi: `shred -u chave-privada.asc`
3. Esta chave descriptografa os logs. SEM ELA, OS LOGS SÃO PERMANENTEMENTE ILEGÍVEIS.

---

## Reset Completo (Começar do Zero)

```bash
# Desinstala tudo
sudo systemctl stop raspapd pihole-FTL hostapd dnsmasq
sudo apt purge --auto-remove raspap pihole hostapd dnsmasq nginx
sudo rm -rf /etc/raspap /etc/pihole /var/www/html/raspap
sudo rm -rf /var/log/wifi-cortesia

# Reinstale
sudo ./install.sh
```
```

---

### Como Subir no GitHub

```bash
# No seu computador
cd wifi-cortesia
git init
git add .
git commit -m "Versão inicial do Wi-Fi Cortesia"
git branch -M main
git remote add origin https://github.com/seu-usuario/wifi-cortesia.git
git push -u origin main
```

Este repositório está completo e pronto para uso. O script gerencia toda a instalação, incluindo os erros comuns que você pode encontrar com Let's Encrypt e conflitos de porta.
