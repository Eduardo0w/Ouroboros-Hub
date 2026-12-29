<div align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT--BR-Portugu%C3%AAs-d4af37?style=for-the-badge" alt="Português (Atual)" /></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-1f2937?style=for-the-badge" alt="Switch to English" /></a>
</div>

<div align="center">

# Ouroboros Hub

**Hub desktop ultraleve para Windows feito em Rust + Tauri v2 — biblioteca unificada de jogos e emuladores, motor DNS local (Ouroboros Shield), analisador de disco, monitor de processos e utilitários sob demanda com zero telemetria.**

![Tauri v2](https://img.shields.io/badge/Framework-Tauri%20v2-10b981?style=for-the-badge&logo=tauri&logoColor=ffffff)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Engine](https://img.shields.io/badge/Core-Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)](#ouroboros-shield)
[![Idiomas](https://img.shields.io/badge/Idiomas-PT--BR%20%7C%20ENG-2563eb?style=for-the-badge)](#personalização-e-configurações)
[![Licença](https://img.shields.io/badge/License-Proprietary-1f2937?style=for-the-badge)](LICENSE)
[![Releases](https://img.shields.io/github/v/release/Eduardo0w/ouroboros-hub?style=for-the-badge&color=d4af37)](../../releases/latest)

[Baixar Última Versão](../../releases/latest) • [Capturas de Tela](#capturas-de-tela) • [Ouroboros Shield](#ouroboros-shield) • [Privacidade](#privacidade-e-segurança) • [Reportar Bug](../../issues)

</div>

---

<div align="center">
  <img src="assets/OuroborosHUB_Home.png" alt="Ouroboros Hub — Home" width="900" />
</div>

---

## Capturas de Tela

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Library.png" alt="Biblioteca Unificada" width="100%" /><br />
      <b>Biblioteca Unificada</b> — 10 launchers, emuladores e <i>Modo Sem Pressão</i>
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_DiskSpace.png" alt="Analisador de Espaço em Disco" width="100%" /><br />
      <b>Disk Space</b> — gráfico interativo e limpeza segura com proteção do sistema
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Statistics.png" alt="Estatísticas e Ranking de Tempo" width="100%" /><br />
      <b>Estatísticas</b> — histórico de horas jogadas e ranking em tempo real
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Proc%26Res.png" alt="Processos e Recursos" width="100%" /><br />
      <b>Processos e Recursos</b> — monitoramento de CPU, GPU e RAM com <i>End Task</i>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Settings%26Appearance.png" alt="Configurações e Aparência" width="100%" /><br />
      <b>Configurações e Aparência</b> — 81 temas, 16 estilos, PT-BR/ENG e módulos visíveis
    </td>
    <td align="center" width="50%">
      <img src="assets/OuroborosHUB_Profile.png" alt="Perfil Personalizável" width="100%" /><br />
      <b>Perfil</b> — banner, avatar, vitrine de 8 jogos e exportação de Cartão PNG
    </td>
  </tr>
</table>

---

## Principais Recursos

### Biblioteca, Estatísticas e Perfil
- **Detecção automática em 10 plataformas:** sincroniza jogos, tempo de uso e emuladores (*Steam, Epic Games, GOG Galaxy, Riot Client, EA App, Ubisoft, Battle.net, Rockstar, Xbox App e HoYoPlay*), além de **Scan Profundo de Emuladores** e cadastro manual de jogos ou aplicativos.
- **Modo Sem Pressão e Coleções:** navegue em grade ou lista, fixe favoritos na Home, crie coleções personalizadas e acompanhe seu ranking completo de tempo jogado.
- **Perfil personalizável (opcional):** use todos os recursos localmente sem criar conta, ou faça login para liberar perfil com banner e avatar, **vitrine de 8 jogos** reordenável, exportação de **Cartão PNG**, lista de amigos e **Discord Rich Presence**.
- **Integrações sob demanda:** suporte a **RetroAchievements** e **Ofertas Oficiais (IsThereAnyDeal)** com chaves salvas exclusivamente no seu PC (protegidas via Windows DPAPI), além de **Grupos P2P / Radmin** com compartilhamento de tela em 5 presets inteligentes de bitrate (`Auto`, `Eco`, `Standard`, `High` e `Ultra`).

### Utilitários de Sistema Ultraleves
- **Home e Mini-HUD:** gráficos ao vivo de CPU, GPU (com temperatura), RAM e rede, relógio, jogos recentes e Mini-HUD flutuante com atalho global (`Alt+O`).
- **Disk Space:** mapeia unidades e pastas com gráfico interativo, atalhos rápidos (*Desktop, Downloads, Documentos, AppData*) e envio seguro para a Lixeira com bloqueio em diretórios críticos do sistema.
- **Processos e Recursos:** lista agrupada de processos com filtro por nome ou PID, opção de ocultar processos do sistema e controle rápido de *End Task*.
- **Zero excesso em segundo plano:** módulos, telemetria e janelas auxiliares consomem recursos apenas enquanto abertos; fechar ou trocar de aba libera RAM e GPU imediatamente.

### Personalização e Configurações
- **Troca instantânea entre PT-BR e ENG:** mudança ao vivo do idioma na interface principal, Mini-HUD, PiP, bandeja do sistema e extensão do navegador — sem precisar reiniciar.
- **Customização visual completa:** **81 temas integrados**, **16 estilos de interface/Mini-HUD**, **9 variantes da serpente Ouroboros**, além de editor completo de cores, bordas e papel de parede.
- **Barra lateral modular e reordenável:** escolha exatamente quais abas e módulos aparecem em *Abas e Módulos Visíveis* e arraste os botões para a ordem que preferir.

---

## Ouroboros Shield

<div align="center">
  <img src="assets/OuroborosHUB_Shield.png" alt="Ouroboros Hub — Aba Shield" width="880" />
</div>

O **Ouroboros Shield** combina bloqueio a nível de sistema (DNS local em Rust) com proteção no navegador, mantendo consumo mínimo de memória e CPU.

- **Motor DNS local (`127.0.0.1:53`):** filtra anúncios, telemetria e rastreadores em todo o Windows (IPv4 e IPv6) antes mesmo de a conexão sair do PC.
- **Modo Headless (`0% GPU` com a Hub fechada):** ao fechar a janela principal com o Shield ligado, a interface WebView2 é totalmente encerrada enquanto o motor DNS e a extensão continuam ativos na bandeja do sistema.
- **CNAME Uncloaking (RFC 1035):** inspeciona respostas DNS para detectar e bloquear rastreadores disfarçados sob subdomínios próprios.
- **DNS Rebind Protection nativo:** inspeciona respostas `A` e `AAAA` vindas do upstream e bloqueia domínios externos que tentem resolver para IPs privados ou de loopback (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, ULA/link-local e IPv4 mapeados), preservando rede local e whitelist.
- **Lista HaGeZi Multi PRO (`~240 mil` domínios):** baixada sob demanda diretamente das fontes oficiais, com suporte a whitelist personalizada.
- **Extensão complementar (Manifest V3):** camada adicional no navegador (em **PT-BR** e **ENG**) para bloqueio cosmético e regras de URL sincronizadas via ponte local autenticada.
- **Modo Sem UAC (serviço sob demanda):** autorize uma única vez para ligar e desligar o DNS sem popups repetitivos — quando o DNS está desligado, o serviço `OuroborosShieldHelper` permanece parado (`Stopped / Manual`), usando **0 MB de RAM e 0% de CPU**.
- **Fail-Safe automático:** restaura o DNS original (DHCP ou estático) automaticamente ao encerrar a Hub, finalizar a tarefa no Gerenciador de Tarefas, desligar o PC ou recuperar de uma queda de energia.
- **Histórico em Ring Buffer na RAM:** registro recente de bloqueios com tamanho fixo na memória — sem crescimento infinito de RAM e sem gravações constantes no SSD.

---

## Download e Instalação

1. Acesse a aba **[Releases](../../releases/latest)** e baixe o instalador mais recente para Windows (`x64`).
2. Execute o instalador e abra a **Ouroboros Hub**.
3. *(Opcional recomendado)* Na aba **Shield**, clique em **Autorizar Modo Sem UAC** uma única vez para ativar o serviço sob demanda e o fail-safe silencioso.

> [!NOTE]
> **Aviso do Windows SmartScreen:** por ser um projeto independente sem certificado pago de assinatura de código, o Windows pode exibir a tela *"O Windows protegeu o computador"* na primeira execução. Clique em **Mais informações → Executar assim mesmo** e, se desejar, confira o hash `SHA-256` publicado na descrição da Release antes de instalar:
>
> ```powershell
> Get-FileHash "Ouroboros-Hub_2.7.9_x64-setup.exe" -Algorithm SHA256
> ```

**Requisitos:** Windows 10 ou Windows 11 (64-bit) e Microsoft Edge WebView2 Runtime (já incluso no Windows 11).

---

## Privacidade e Segurança

- **Zero telemetria:** a Ouroboros Hub não coleta histórico de navegação, não envia logs externos e não registra domínios permitidos.
- **Tráfego local restrito e autenticado:** a ponte entre a Hub e a extensão roda exclusivamente em `127.0.0.1` com token local, proteção anti-CSRF e validação estrita contra DNS Rebinding; consultas DNS permitidas vão direto para resolvedores públicos confiáveis (`1.1.1.1` / `9.9.9.9`).
- **Serviço auxiliar isolado e auditável:** o `OuroborosShieldHelper` e sua tarefa de recuperação ficam em diretório protegido (`C:\Program Files\OuroborosShieldHelper`) com ACLs restritas a `SYSTEM` e `Administrators`, executando apenas operações fixas de backup/restauração de DNS e com remoção em 1 clique na aba Shield.
- **Isolamento de WebView, DPAPI e atualizações assinadas:** WebViews externas rodam isoladas sem acesso ao IPC local, chaves de API fornecidas pelo usuário são criptografadas com **Windows DPAPI** e atualizações automáticas exigem validação criptográfica **Minisign**.

---

## Créditos e Listas de Bloqueio

O **Ouroboros Shield** (motor DNS local e extensão Manifest V3) utiliza listas de filtros mantidas pela comunidade:

- **[HaGeZi's DNS Blocklists](https://github.com/hagezi/dns-blocklists)** (incluindo **Multi PRO**) — base usada no bloqueio local de DNS (IPv4/IPv6) contra anúncios, rastreadores e telemetria no sistema inteiro (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)**).
- **[EasyList, EasyPrivacy, EasyList Portuguese & Fanboy's Social Blocking List](https://easylist.to/)** — regras de rede (DNR) e filtros cosméticos compilados na extensão para bloqueio de anúncios globais, rastreadores, widgets sociais e sites em português (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)** / **[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)**).
- **[uBlock Origin Filter Lists (uAssets)](https://github.com/uBlockOrigin/uAssets)** (`privacy.txt`, `filters.txt` e `quick-fixes.txt`) — regras de rede compatíveis com Manifest V3 usadas nas camadas de privacidade e *ad-recovery* (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)**).
- **[Peter Lowe's Ad and Tracking Server List](https://pgl.yoyo.org/adservers/)** — lista comunitária de domínios de anúncios e rastreamento integrada à camada principal de bloqueio da extensão (`ads_core.json`).
- **[EasyList Cookie List (Fanboy's Cookie Monster)](https://easylist.to/)** ([`fanboy-cookiemonster.txt`](https://secure.fanboy.co.nz/fanboy-cookiemonster.txt)) — regras de rede opcionais compiladas em `rules/cookies.json` contra banners de cookies e scripts de consentimento (LGPD/GDPR); vem **desativada por padrão** para evitar travar rolagem, login ou *checkout* em alguns sites (**[GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)** / **[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)**).

**Aviso e conformidade:** as listas do motor DNS são baixadas sob demanda diretamente das fontes oficiais pelo usuário; os arquivos de regras compilados e o script de conversão da extensão seguem suas respectivas licenças acima (detalhadas também em [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt)). A Ouroboros Hub é um projeto independente e não é afiliada ou oficialmente endossada por nenhum dos mantenedores das listas.

---

## Licença e Direitos Autorais

**Copyright © 2026 Eduardo0w (Ouroboros Hub). Todos os direitos reservados.**

Este repositório destina-se exclusivamente à apresentação do projeto, documentação, registro de problemas (**Issues**) e distribuição de instaladores oficiais (**Releases**). O código-fonte da Ouroboros Hub é proprietário e fechado. O uso pessoal dos binários oficiais é gratuito; redistribuição não autorizada, modificação dos binários ou engenharia reversa não são permitidas sem autorização prévia do autor. Consulte o arquivo [`LICENSE`](LICENSE) para os termos completos.
