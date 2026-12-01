# TerraCampo — protótipo de apoio à ABNT NBR 15749

Aplicação web instalável (PWA), feita com HTML, CSS e JavaScript, sem conta nem servidor de dados. Abre no celular e, após a primeira visita pela internet, pode funcionar sem conexão. As informações ficam no armazenamento do navegador do próprio aparelho. Use **Exportar dados** para fazer cópias de segurança.

## Funções incluídas

- Distâncias da sonda em 57%, 62% e 67% da distância até a estaca de corrente.
- Registro de vários pontos de resistência, cada um com três leituras, média aritmética e triagem da diferença lateral em relação à leitura central.
- Registro de medições de passo e toque com tensão, corrente e razão U/I.
- Relatório de campo para impressão ou salvamento em PDF pelo navegador.
- Exportação e importação de dados em JSON; uso offline após instalação.
- Interface voltada ao celular, com menu fixo de quatro botões na parte de baixo da tela.

## Limite técnico desta versão

Este é um protótipo de apoio, **não uma implementação integral ou certificada da NBR 15749**. A norma abrange outros métodos de medição e requisitos de instrumentação e procedimento. A validação da edição aplicável, do critério de patamar, das condições de ensaio e dos limites admissíveis de passo e toque depende do profissional responsável e do projeto. O aplicativo não emite aprovação ou reprovação técnica.

Para fechar a versão de uso profissional, comparar com a cópia licenciada da norma usada pelo responsável e pelo menos dois ensaios reais, incluindo leituras brutas, método, instrumentos e relatório esperado.

## Acesso no celular

Abra o endereço publicado no GitHub Pages. No navegador do celular, use **Adicionar à tela inicial** / **Instalar aplicativo**. A primeira visita precisa de internet; depois, os arquivos do aplicativo ficam disponíveis offline. Não abra o `index.html` diretamente como arquivo, pois o modo offline requer HTTPS ou `localhost`.

Os dados ficam no armazenamento local do navegador **daquele aparelho e daquele navegador**. O GitHub hospeda os arquivos do aplicativo, mas não recebe nem sincroniza as medições. Trocar de celular, usar outro navegador ou limpar os dados do navegador pode fazer os registros desaparecerem. Exporte o JSON ao final de cada serviço e guarde o PDF do relatório.

## Referências usadas para estruturar o protótipo

- [Trabalho técnico apresentado no CONTECC 2024](https://www.confea.org.br/midias/uploads-imce/contecc%202024/ELE/AN%C3%81LISE_DE_ATERRAMENTOS_PELO_M%C3%89TODO_DA_QUEDA_DE_POTENCIAL_PARA_ELABORA%C3%87%C3%83O_DE_LAUDOS_T%C3%89CNICOS.pdf), descreve as posições de 62% ± 5%, a comparação de 10% e a média das três leituras.
- [Métodos normalizados para medição de resistência de aterramento](https://www.forcaeluz.eng.br/publicacoes/1564/), panorama dos métodos e medições de potenciais.
