# Drª Branding para Claude Code

Pacote pronto para transformar o Claude Code pago de Qaialla Pereira em uma central de produção da Drª Branding: estratégia de marca, design, sites, vídeo social, copy, tráfego, prospecção, propostas e revisão de qualidade.

## O que este pacote faz
- Instala instruções permanentes em CLAUDE.md.
- Adiciona 9 skills próprias em .claude/skills.
- Traz prompts prontos, checklist de segurança, mapa de ferramentas e plano comercial realista.
- Não instala código de terceiros automaticamente.
- Não contém senha, token ou dado pessoal, preço ou nome de cliente.

## Requisitos
- Windows 10 versão 1809 ou superior, ou Windows 11, 64 bits.
- Conta Claude paga com acesso ao Claude Code.
- Git for Windows recomendado.
- Node.js LTS recomendado para sites e automações.
- VS Code ou JetBrains opcional.

## Instalação do Claude Code no Windows
1. Abra o PowerShell pelo menu Iniciar. Não precisa executar como administrador.
2. Cole o comando oficial da Anthropic:
```powershell
irm https://claude.ai/install.ps1 | iex
```
3. Feche e abra o PowerShell novamente.
4. Confira:
```powershell
claude --version
```
5. Entre na pasta do projeto e inicie:
```powershell
cd "$env:USERPROFILE\Documents\doutora-branding-claude-code"
claude
```
6. Faca login com a conta Claude paga quando o navegador abrir.

Alternativa pelo WinGet:
```powershell
winget install Anthropic.ClaudeCode
```
Observacao: instalação por WinGet pode exigir atualizacao manual com winget upgrade Anthropic.ClaudeCode.

## Como usar este pacote
Opcao A, projeto da agência: mantenha está pasta como projeto principal. O CLAUDE.md e as skills em .claude/skills valem dentro dela.
Opcao B, uso em vários projetos: copie CLAUDE.md para a raiz de cada projeto e copie as pastas de .claude/skills para a pasta pessoal %USERPROFILE%\.claude\skills.
Usé o script instalar.ps1 apenas depois de ler o conteúdo. Ele copia arquivos locais e não baixa nada da internet.

## Primeiros comandos dentro do Claude Code
```text
/estrategista-marca Monté o posicionamento da Drª Branding para corretores da Serra Gaúcha.
```
```text
/desenvolvedor-sites Crié a estrutura do site da Drª Branding com página inicial, serviços, processo, ofertas e contato no WhatsApp.
```
```text
/propostas-comerciais Monté uma proposta para uma loja local usando Essencial Captação e Completo.
```
```text
/revisor-qualidade Revise este material comercial, corrija ortografia e remova travessoes.
```

## Plugins oficiais recomendados
Instale um por vez, dentro do Claude Code, e leia as permissões antes de aceitar:
```text
/plugin install frontend-design@claude-plugins-official
/plugin install code-review@claude-plugins-official
/plugin install security-guidance@claude-plugins-official
/plugin install feature-dev@claude-plugins-official
```
Skills oficiais Anthropic:
```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```
Instale apenas o necessário. Plugin e skill podem executar código com suas permissões.

## Estrutura
- CLAUDE.md: memória e regras permanentes.
- .claude/skills: 9 skills da agência.
- docs: comandos, segurança, ferramentas, auditoria e plano de vendas.
- templates: briefings e modelos reutilizáveis.
- instalar.ps1: copia local opcional para a pasta pessoal do Claude.

## Limites honestos
Claude Code não edita vídeo sozinho como um editor humano, não pública sem acesso autorizado, não garante cliente e não substitui videomaker, tráfego bem gerido, atendimento e oferta forte. Ele acelera produção, organiza processo e reduz retrabalho quando Qaialla aprova e direciona.
