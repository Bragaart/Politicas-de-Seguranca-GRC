#  Política de Senhas e Autenticação Multifatorial (MFA)

| Versão | Status | Data | Classificação |
|---|---|---|---|
| 1.0 | Minuta | 31/12/2026 | Público (modelo fictício) |

## 1. Objetivo

Reduzir o risco de acesso indevido e de ataques de *credential stuffing*.

## 2. Escopo

Aplica-se a:

- Colaboradores;
- Terceiros;
- Contas Privilegiadas.
   
## 3. Referências

- ISO/IEC 27001:2022 (Anexo A: 5.15, 5.17, 8.2 e 8.5)
- NIST SP 800-63B-4
- LGPD (Lei nº 13.709/2018, art. 46)

## 4. Diretrizes

### 4.1 Senhas

- Mínimo de **15 caracteres** quando a senha for o único fator de autenticação.
- Mínimo de **12 caracteres** quando a senha for usada com MFA.
- Letras, números, espaços e caracteres especiais são permitidos, sem obrigatoriedade de combinação.
- Senhas reutilizadas, comuns ou presentes em vazamentos conhecidos são proibidas.
- As senhas devem ser armazenadas em gerenciador autorizado pela empresa.

### 4.2 Autenticação multifatorial

O MFA é **obrigatório para todos os usuários** abrangidos por esta política, por meio de aplicativo autenticador ou chave FIDO2. Contas privilegiadas devem usar preferencialmente FIDO2.

A implantação segue as fases abaixo, com prazos contados a partir da aprovação desta política:

| Fase | Público | Prazo máximo |
|---|---|---|
| 1 | Contas privilegiadas (admin, root, nuvem e administração de e-mail) | 15 dias |
| 2 | Acesso remoto e terceiros |60 dias |
| 3 | Demais usuários | 90 dias |

Onde o MFA já estiver ativo, ele deve ser mantido. Enquanto o MFA não for implantado em uma conta, vale o mínimo de 15 caracteres.

### 4.3 Proteção contra tentativas automatizadas

Os sistemas devem limitar as tentativas de autenticação malsucedidas e registrar os eventos para monitoramento.

### 4.4 Comprometimento de credenciais

Em caso de comprometimento ou suspeita, a senha deve ser trocada **imediatamente** e as sessões ativas encerradas.

## 5. Exceções

### 5.1 Sistemas legados

Sistemas legados sem suporte a MFA ou FIDO2 exigem:

- aprovação formal da área de Segurança da Informação;
- prazo máximo de **20 dias** para regularização e revalidação;
- controles compensatórios: restrição de acesso por IP ou VPN e monitoramento intensivo de logs.

### 5.2 Restrição orçamentária

Quando houver restrição orçamentária comprovada para adequar um sistema:

- o prazo poderá ser ampliado para até **40 dias**, mediante aprovação formal da Alta Direção e da Segurança da Informação;
- cada exceção deve ter responsável, plano de ação e data de expiração;
- cada renovação exige nova análise de risco e nova aprovação, até o limite total de **180 dias**;
- o risco será registrado como, no mínimo, **alto**;
- os controles compensatórios e a revisão periódica de acessos permanecem ativos durante todo o período.

## 6. Papéis e responsabilidades

| Papel | Responsabilidade |
|---|---|
| Alta Direção | Aprovar a política, os recursos e as exceções orçamentárias |
| Segurança da Informação | Manter a política, avaliar exceções e monitorar a conformidade |
| TI | Implantar os controles técnicos e o gerenciador de senhas |
| Usuários | Cumprir a política e comunicar imediatamente suspeitas de comprometimento |

## 7. Não conformidade e revisão

O descumprimento será registrado e tratado conforme as normas internas e os contratos aplicáveis, podendo resultar em suspensão do acesso.

Esta política será revisada a cada **12 meses**, ou antes, após incidentes ou mudanças relevantes em requisitos legais, tecnológicos ou de negócio.



