<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT--BR-Portugu%C3%AAs-d4af37?style=for-the-badge" alt="Português (Atual)" /></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-1f2937?style=for-the-badge" alt="Switch to English" /></a>
</div>

# Ouroboros Hub

**Central desktop ultraleve para Windows construída em Rust + Tauri v2 — biblioteca unificada de jogos e emuladores, motor DNS local (Ouroboros Shield), análise de disco, monitor de processos e utilitários sob demanda com zero telemetria.**

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Engine](https://img.shields.io/badge/Core-Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)](#ouroboros-shield)
[![Languages](https://img.shields.io/badge/Idiomas-PT--BR%20%7C%20ENG-2563eb?style=for-the-badge)](#personalização-e-configurações)
[![License](https://img.shields.io/badge/License-Proprietary-1f2937?style=for-the-badge)](#licença-e-direitos-autorais)
[![Releases](https://img.shields.io/github/v/release/Eduardo0w/ouroboros-hub?style=for-the-badge&color=d4af37)](../../releases/latest)

[⬇️ Baixar Última Versão](../../releases/latest) • [🖼️ Galeria](#-galeria-de-telas) • [🛡️ Ouroboros Shield](#ouroboros-shield) • [🔒 Privacidade](#privacidade-e-segurança) • [🐛 Reportar Bug](../../issues)

</div>

---

<div align="center">
  <img src="assets/OuroborosHUB_Home.png" alt="Ouroboros Hub — Home" width="900" />
</div>

---

## 🖼️ Galeria de Telas

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Library.png" alt="Biblioteca Unificada" width="100%" /><br />
      <b>Biblioteca Unificada</b> — 10 launchers, emuladores e <i>No-Pressure Mode</i>
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_DiskSpace.png" alt="Análise de Espaço em Disco" width="100%" /><br />
      <b>Disk Space</b> — gráfico interativo e limpeza segura com proteção de sistema
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Statistics.png" alt="Estatísticas e Ranking de Tempo" width="100%" /><br />
      <b>Statistics</b> — histórico de horas jogadas e ranking de uso em tempo real
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Proc%26Res.png" alt="Processos e Recursos" width="100%" /><br />
      <b>Processes &amp; Resources</b> — monitoramento de CPU, GPU e RAM com <i>End Task</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Settings%26Appearance.png" alt="Configurações e Aparência" width="100%" /><br />
      <b>Settings &amp; Appearance</b> — 81 temas, 16 estilos, PT-BR/ENG e módulos visíveis
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Profile.png" alt="Perfil Customizável" width="100%" /><br />
      <b>Profile</b> — banner, avatar, vitrine de 8 jogos e exportação em PNG Card
    </td>
  </tr>
</table>

---

## Principais Recursos

### 🎮 Biblioteca, Estatísticas e Perfil
- **Detecção automática de 10 plataformas:** sincroniza jogos, tempo de jogo e emuladores (*Steam, Epic Games, GOG Galaxy, Riot Client, EA App, Ubisoft, Battle.net, Rockstar, Xbox App e HoYoPlay*), além de suporte a **Deep Emulator Scan** e adição manual de apps/jogos.
- **No-Pressure Mode & Coleções:** organize sua biblioteca em grade ou lista, fixe favoritos na Home, crie coleções personalizadas e acompanhe seu ranking completo de tempo jogado.
- **Perfil personalizável (opcional):** use 100% dos recursos localmente sem conta, ou vincule sua conta para liberar perfil com banner/avatar customizados, vitrine de até **8 jogos arrastáveis**, exportação de **PNG Card**, lista de amigos e **Discord Rich Presence**.
- **Integrações sob demanda:** suporte a **RetroAchievements** e **Official Deals (IsThereAnyDeal)** com chaves salvas exclusivamente no seu PC (protegidas por Windows DPAPI), além de **Grupos P2P / Radmin** com compartilhamento de tela em 5 presets inteligentes de bitrate (`Auto`, `Eco`, `Padrão`, `Alta` e `Ultra`).

### 🖥️ Utilitários de Sistema Ultraleves
- **Home & Mini-HUD:** gráficos ao vivo de CPU, GPU (com temperatura), RAM e rede, relógio, jogos recentes e Mini-HUD flutuante com atalho global (`Alt+O`).
- **Disk Space:** mapeia discos e pastas com gráfico interativo, atalhos rápidos (*Desktop, Downloads, Documents, AppData*) e envio seguro para a Lixeira com trava em pastas críticas do sistema.
- **Processes & Resources:** lista agrupada de processos com filtro por nome ou PID, ocultação opcional de processos do sistema e encerramento rápido (*End Task*).
- **Zero peso em segundo plano:** módulos, telemetria e janelas auxiliares só consomem recursos enquanto estão abertos; ao fechar ou trocar de aba, a RAM e a GPU são liberadas imediatamente.

### 🎨 Personalização e Configurações
- **PT-BR e ENG instantâneos:** troca de idioma em tempo real para toda a interface, Mini-HUD, PiP, bandeja do sistema e extensão do navegador — sem reiniciar.
- **Aparência totalmente customizável:** **81 temas prontos**, **16 estilos de interface/Mini-HUD**, **9 variantes da serpente Ouroboros** e editor completo de cores, bordas e wallpaper.
- **Menu modular e reordenável:** escolha exatamente quais abas e módulos exibir em *Tabs & Visible Modules* e arraste qualquer botão do menu lateral para a ordem que preferir.

---

## Ouroboros Shield

<div align="center">
  <img src="assets/OuroborosHUB_Shield.png" alt="Ouroboros Hub — Aba Shield" width="880" />
</div>

O **Ouroboros Shield** combina bloqueio a nível de sistema (DNS local em Rust) com proteção no navegador, mantendo consumo mínimo de memória e CPU.

- **Motor DNS local (`127.0.0.1:53`):** filtra anúncios, telemetria e rastreadores em todo o Windows (IPv4 e IPv6) antes mesmo de a conexão sair do PC.
- **Modo Headless (0% GPU com a Hub fechada):** ao fechar a janela principal com o Shield ligado, a interface WebView2 é totalmente encerrada enquanto o motor DNS e a extensão continuam ativos na bandeja do sistema.
- **CNAME Uncloaking (RFC 1035):** inspeciona respostas DNS para detectar e bloquear rastreadores disfarçados sob subdomínios próprios.
- **DNS Rebind Protection nativo:** inspeciona respostas `A` e `AAAA` vindas do upstream e bloqueia domínios externos que tentem resolver para IPs privados ou de loopback (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, ULA/link-local e IPv4 mapeados), preservando rede local e whitelist.
- **Lista HaGeZi Multi PRO (~240 mil domínios):** baixada sob demanda diretamente das fontes oficiais, com suporte a whitelist personalizada.
- **Extensão complementar (Manifest V3):** camada adicional no navegador (em **PT-BR** e **ENG**) para bloqueio cosmético e regras de URL sincronizadas via ponte local autenticada.
- **Modo Sem UAC (serviço sob demanda):** autorize uma única vez para ligar e desligar o DNS sem popups repetitivos — quando o DNS está desligado, o serviço `OuroborosShieldHelper` permanece parado (`Stopped / Manual`), usando **0 MB de RAM e 0% de CPU**.
- **Fail-Safe automático:** restaura o DNS original (DHCP ou estático) automaticamente ao encerrar a Hub, finalizar a tarefa no Gerenciador de Tarefas, desligar o PC ou recuperar de uma queda de energia.
- **Histórico em Ring Buffer na RAM:** registro recente de bloqueios com tamanho fixo na memória — sem crescimento infinito de RAM e sem gravações constantes no SSD.

---

## Download e Instalação

1. Acesse a aba **[Releases](../../releases/latest)** e baixe o instalador mais recente para Windows (`x64`).
2. Execute o instalador e abra a **Ouroboros Hub**.
3. *(Opcional recomendado)* Na aba **Shield**, clique em **Autorizar Modo Sem UAC** uma única vez para ativar o serviço sob demanda e o fail-safe silencioso.

> **Aviso do Windows SmartScreen:** por ser um projeto independente sem certificado pago de assinatura de código, o Windows pode exibir a tela *"O Windows protegeu o computador"* na primeira execução. Clique em **Mais informações → Executar assim mesmo** e, se desejar, confira o hash `SHA-256` publicado na descrição da Release antes de instalar:
>
> ```powershell
> Get-FileHash "Ouroboros-Hub_2.7.9_x64-setup.exe" -Algorithm SHA256
> ```

**Requisitos:** Windows 10 ou Windows 11 (64-bit) e Microsoft Edge WebView2 Runtime (já incluso no Windows 11).

---

## Privacidade e Segurança

- **Zero telemetria:** a Ouroboros Hub não coleta histórico de navegação, não envia logs externos e não registra domínios permitidos.
- **Tráfego restrito e autenticado:** a ponte entre a Hub e a extensão opera exclusivamente em `127.0.0.1` com autenticação por token local, proteção anti-CSRF e validação estrita contra DNS Rebinding; consultas DNS não bloqueadas seguem diretamente para resolvers públicos confiáveis (`1.1.1.1` / `9.9.9.9`).
- **Serviço isolado e auditável:** o `OuroborosShieldHelper` e a tarefa de recuperação de boot ficam instalados em diretório protegido (`C:\Program Files\OuroborosShieldHelper`) com ACL restrita a `SYSTEM` e `Administrators`, executando apenas operações fixas de backup/restauração de DNS e podendo ser removidos em 1 clique na aba Shield.
- **Isolamento de WebViews, DPAPI e Updates Assinados:** todas as WebViews externas operam isoladas sem acesso ao IPC local, chaves configuradas pelo usuário são armazenadas com criptografia **Windows DPAPI** e as atualizações automáticas exigem verificação criptográfica **Minisign**.

---

## Créditos e Listas de Bloqueio

O motor DNS local do **Ouroboros Shield** utiliza as listas de bloqueio mantidas pelo projeto **[HaGeZi's DNS Blocklists](https://github.com/hagezi/dns-blocklists)** (incluindo a lista **Multi PRO**), distribuídas sob a licença **GNU GPL-3.0**.

- **Projeto oficial:** https://github.com/hagezi/dns-blocklists
- **Aviso:** As listas de filtros são baixadas sob demanda diretamente das fontes oficiais pelo usuário. A Ouroboros Hub é um projeto independente e não é afiliada nem endossada oficialmente pelo autor das listas HaGeZi.

---

## Licença e Direitos Autorais

**Copyright © 2026 Ouroboros Hub. Todos os direitos reservados (*All Rights Reserved*).**

Este repositório destina-se exclusivamente à apresentação do projeto, documentação, acompanhamento de bugs (**Issues**) e distribuição dos instaladores oficiais (**Releases**). O código-fonte da Ouroboros Hub é proprietário e fechado. O uso pessoal dos binários oficiais é gratuito; a redistribuição não autorizada, modificação dos binários ou engenharia reversa não são permitidas sem autorização prévia do autor.
