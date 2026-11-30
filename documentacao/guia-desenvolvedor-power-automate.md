# Guia do Desenvolvedor — Power Automate Intercompany

Este guia orienta a continuidade, manutenção e validação dos fluxos Power Automate que apoiam o processo Intercompany. Ele registra o comportamento esperado informado pela área e os pontos observados nos pacotes exportados disponíveis no repositório.

> **Importante:** os arquivos ZIP em `power-automate` são exportações de referência, não uma confirmação do estado publicado no ambiente. Antes de alterar ou republicar um fluxo, confira a versão ativa no Power Automate e seu histórico de execução.

## 1. Ambiente de desenvolvimento

1. Acesse [make.powerautomate.com](https://make.powerautomate.com/).
2. Selecione o ambiente **Receita_NL_E_PRO**.
3. Use a identidade de serviço **SVC_INTERHO** para configurar e validar os fluxos, conforme as permissões concedidas.
4. Confirme se as conexões de SharePoint, Excel Online, Outlook e Teams estão autenticadas e pertencem à identidade aprovada para operação. Não deixe a execução depender da conexão pessoal de um desenvolvedor.

Os pacotes exportados podem solicitar conexões na importação. Revise cada conexão no ambiente de destino; não presuma que uma conexão do pacote será resolvida automaticamente para SVC_INTERHO.

## 2. Visão dos fluxos

| Fluxo | Objetivo operacional | Situação observada nos pacotes |
|---|---|---|
| **Monitoramento Doc SAP** | Identificar novos documentos SAP ligados à Receita e enviar e-mail aos destinatários com nome do arquivo e número do documento. | Há uma exportação com execução recorrente a cada 30 minutos, leitura de uma tabela Excel, filtro por documento SAP preenchido e e-mail ainda não indicado como enviado. A persistência do envio e os destinatários precisam ser validados. |
| **Conciliações** | A cada 30 minutos, verificar documentos criados na pasta compartilhada com a Accenture, disponibilizar um ZIP no Teams para download e processamento pelo analista. | A exportação contém a recorrência de 30 minutos, leitura de um arquivo do SharePoint, criação de `NewFiles.zip` e postagem em canal. É necessário validar se o arquivo criado é realmente um ZIP e se reúne todos os documentos esperados. |
| **Navigator** | Em tratativa com a Accenture. Quando finalizado, deve seguir o padrão de Conciliações: detectar arquivos, preparar ZIP e disponibilizá-lo no canal do Teams para o analista. | A exportação atual monitora uma pasta do Navigator e envia uma mensagem para um chat pessoal. Não demonstra a geração de ZIP nem a publicação em canal. Não considerar o fluxo pronto para o processo-alvo. |

## 3. Monitoramento Doc SAP

### Comportamento esperado

- Verificar os novos documentos SAP relacionados ao time de Receita.
- Enviar e-mail aos destinatários definidos pelo processo.
- Incluir no e-mail o **nome do arquivo** e o **número do Doc SAP**.
- Evitar notificar novamente um documento que já foi processado.

### Conferir no fluxo

1. Confirme a origem do Excel e a tabela estruturada que contém os registros. A exportação aponta para o arquivo `Controle Batchs Complementares Consolidado.xlsx`; valide no SharePoint o caminho e a tabela ativos.
2. Confirme os nomes das colunas usadas para o número SAP, o nome do arquivo e o estado de envio. A exportação referencia `Nº Documento SAP`, `nome aquivo` e `Email Enviado`; verifique os nomes reais e corrija inconsistências de cabeçalho com cuidado.
3. Confira a recorrência de 30 minutos e o fuso horário do ambiente.
4. Valide a lista de destinatários com o responsável da Receita. Os destinatários configurados no fluxo não devem ser considerados definitivos só por constarem no pacote.
5. Garanta que, após um e-mail enviado com sucesso, o registro seja atualizado para impedir reenvios na próxima execução. A exportação disponível não evidencia uma ação de atualização desse estado; este é um ponto prioritário a confirmar/corrigir.
6. Defina o tratamento de falha: um erro no envio não deve marcar o documento como enviado; registre a falha no histórico e permita uma nova tentativa controlada.

### Teste mínimo

Use um registro de teste com arquivo e número SAP preenchidos e estado de envio vazio. Confirme que o e-mail contém ambos os valores, que o registro fica marcado após sucesso e que uma execução subsequente não duplica a notificação. Teste também uma falha de envio e confirme que o registro continua elegível para nova tentativa.

## 4. Conciliações

### Comportamento esperado

1. Verificar a cada 30 minutos a pasta compartilhada com a Accenture.
2. Identificar os documentos criados desde a última execução, sem perder arquivos nem processar repetidamente os mesmos.
3. Preparar um ZIP válido com os documentos a disponibilizar.
4. Publicar no canal do Teams a referência ou o link de download.
5. O usuário/analista baixa o ZIP e segue o processo pelo executável `automacao_intercompany.exe`, conforme o [Guia do Usuário](guia-usuario-getting-started.md).

### Conferir no fluxo

- Confirme o site e a pasta monitorada no SharePoint, incluindo a biblioteca e o caminho compartilhados com a Accenture.
- Valide como o fluxo distingue itens novos de itens já incluídos em um pacote. Defina uma estratégia de idempotência para que arquivos existentes não sejam esquecidos nem enviados repetidamente.
- Valide a criação do ZIP com um arquivo de teste: o arquivo baixado deve abrir como ZIP e conter os documentos esperados. Na exportação atual, a ação cria um arquivo chamado `NewFiles.zip` usando o conteúdo de um arquivo como corpo; o pacote, por si só, não comprova que houve compactação nem agregação de todos os arquivos.
- Confira a pasta de destino, o nome do ZIP e se a execução pode sobrescrever um pacote anterior com o mesmo nome.
- Confirme o canal e a mensagem do Teams. A mensagem deve apontar para o arquivo efetivamente criado e acessível ao analista, não apenas exibir um nome.
- Verifique permissões de leitura do canal e da localização do ZIP para os usuários que farão o download.

### Teste mínimo

Coloque mais de um arquivo não sensível na pasta de teste. Aguarde uma execução ou use a opção de teste do fluxo. Confirme o conteúdo do ZIP, o link no canal, o acesso por um usuário analista e que uma segunda execução não publique novamente os mesmos documentos sem necessidade.

## 5. Navigator

O fluxo está em tratativa com a Accenture. Até que o desenho e o acesso estejam acordados, trate a exportação disponível apenas como referência técnica.

### Comportamento-alvo

Adotar as mesmas características de Conciliações:

- monitorar a pasta compartilhada acordada com a Accenture;
- identificar arquivos novos com controle contra duplicidade;
- agrupar/compactar os arquivos em um ZIP válido;
- publicar no canal do Teams o link para download;
- permitir que o analista baixe os arquivos e continue o processamento pelo `automacao_intercompany.exe`.

### Diferença da exportação atual

O pacote disponível configura um gatilho para alterações na pasta `Navigator SLA_VOLUMES/2026` e publica uma mensagem em chat pessoal. Ele não demonstra criação de ZIP, envio ao canal de operação nem o ciclo de download esperado. Antes de adaptar o fluxo:

1. Confirme com a Accenture a pasta, os formatos, o padrão de nomes, a periodicidade e os responsáveis pelo acesso.
2. Defina com a área se a entrega deve ser um pacote por arquivo novo ou um único pacote com todos os itens identificados no intervalo.
3. Alinhe a publicação e permissões do canal do Teams com a equipe usuária.
4. Implemente e teste a mesma proteção contra duplicidade e a validação do ZIP descritas para Conciliações.

## 6. Publicação e manutenção

Antes de publicar alterações:

1. Registre qual fluxo e ambiente serão alterados e exporte uma cópia de segurança da versão atual.
2. Confirme que a alteração está no ambiente **Receita_NL_E_PRO** e que as conexões usam a identidade aprovada.
3. Revise gatilhos, recorrências, fuso horário, pastas, tabelas, destinatários e canal do Teams.
4. Faça um teste controlado com arquivos e dados de teste; não use documentos reais de fechamento para validar uma configuração ainda não aprovada.
5. Revise o histórico de execução e confirme que cada etapa concluiu com sucesso.
6. Só então habilite o fluxo para operação e informe os usuários sobre qualquer mudança de comportamento.

Não inclua senhas, tokens ou outros segredos neste guia ou nos arquivos de configuração. Evite deixar destinatários, canais e conexões vinculados à conta pessoal de quem desenvolve.

## 7. Diagnóstico operacional

Quando uma execução falhar ou não produzir o resultado esperado:

1. Abra o fluxo no ambiente correto e consulte o **Histórico de execuções** no horário da ocorrência.
2. Identifique a primeira ação com falha e confira os detalhes de entrada/saída antes de alterar o fluxo.
3. Para erros de acesso, valide a conexão da identidade SVC_INTERHO, as permissões no SharePoint/Teams e a existência do arquivo ou pasta configurados.
4. Para e-mail SAP ausente ou repetido, confira os valores das colunas, o filtro e a atualização do estado de envio.
5. Para ZIP ausente ou inválido, baixe o artefato de teste e valide o conteúdo, o formato e as permissões do link postado.
6. Registre o horário, o nome do fluxo, a etapa com falha e a ação corretiva para facilitar o acompanhamento.

## 8. Pacotes de referência no repositório

Exportações disponíveis em `power-automate` (capturadas em 30/11/2026):

- [Monitoramento Doc SAP](../power-automate/monitoramentodocSAP_20261130133512.zip)
- [Conciliações](../power-automate/conciliações_20261130135723.zip)
- [Navigator](../power-automate/navigator_20261130140500.zip)

Use esses pacotes para consultar a definição exportada. O estado publicado, as conexões válidas e a configuração final devem ser confirmados diretamente no Power Automate.
