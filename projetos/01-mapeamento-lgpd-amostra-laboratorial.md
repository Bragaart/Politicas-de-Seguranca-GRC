# Mapeamento LGPD: o caminho de uma amostra laboratorial

> Estudo de caso **fictício**, para fins educacionais. Status: **Minuta em revisão**.

## 1. Objetivo

Mapear onde dados pessoais passam, do cadastro do paciente à entrega do laudo, e propor controles para os principais riscos.

## 2. Fluxo e registro das operações (LGPD, art. 37)

| Etapa | Dados tratados | Quem acessa | Onde ficam |
|---|---|---|---|
| 1. Cadastro | Nome, CPF, nascimento, contato, convênio | Recepção | Sistema do laboratório |
| 2. Coleta e identificação | Nome, código da amostra, exames pedidos | Equipe de coleta | Etiqueta e sistema |
| 3. Triagem e centrifugação | Código da amostra, exames | Área técnica | Bancada e sistema |
| 4. Análise | Resultados (dado sensível de saúde) | Analistas | Analisadores e sistema |
| 5. Liberação do laudo | Identificação e resultados | Responsável técnico | Sistema |
| 6. Valor crítico | Identificação e resultado crítico | Analista e equipe médica | Telefone e registro interno |
| 7. Entrega e guarda | Laudo | Paciente, médico | Portal, impresso e arquivo |

## 3. Bases legais propostas

Dados de saúde são **dados pessoais sensíveis** (art. 5º, II). O tratamento se apoia no art. 11, II:

- **Tutela da saúde** (alínea f), em procedimento realizado por profissionais ou serviços de saúde.
- **Obrigação legal ou regulatória** (alínea a), para registros e guarda exigidos por normas sanitárias.

Os prazos de guarda devem ser definidos conforme a norma sanitária aplicável (ponto a validar).

## 4. Matriz de risco

Probabilidade (P) e impacto (I) de 1 a 5. Nível = P x I: 1–6 baixo, 8–12 médio, 15–25 alto. Os valores são hipóteses do estudo.

| ID | Risco | P | I | Nível | Controles propostos |
|---|---|---|---|---|---|
| R1 | Laudo entregue à pessoa errada | 3 | 4 | 12 (médio) | Conferir dois identificadores; portal com autenticação |
| R2 | Login compartilhado na bancada | 4 | 4 | 16 (alto) | Conta individual, bloqueio de tela, registro de acessos |
| R3 | Ransomware indisponibiliza o sistema | 3 | 5 | 15 (alto) | Backup isolado e testado, MFA, atualizações, plano de contingência |
| R4 | Resultado crítico informado em canal inadequado | 3 | 4 | 12 (médio) | Canal definido, confirmação do receptor e registro |
| R5 | Etiqueta ou impresso descartado sem proteção | 3 | 3 | 9 (médio) | Descarte seguro e fragmentação de documentos |

Controles de acesso e senhas: ver a [Política de Senhas e MFA](../politicas/01-controle-de-acesso-e-senhas.md).

## 5. Incidentes

Quando o incidente puder causar risco ou dano relevante, o controlador comunica a ANPD e os titulares em **3 dias úteis** a partir do conhecimento de que dados pessoais foram afetados (LGPD, art. 48; Resolução CD/ANPD nº 15/2024). Agentes de pequeno porte têm prazo em dobro.

## 6. Próximos passos

- [ ] Validar o fluxo e as notas de risco
- [ ] Definir prazos de guarda e descarte
- [ ] Avaliar a necessidade de um Relatório de Impacto (art. 38)
- [ ] Detalhar o plano de resposta a ransomware
