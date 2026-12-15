# giro-dados (arquivo pronto para o repositório público)

`pedagios.csv` é a base de praças/tarifas que o Giro baixa no botão
"Atualizar base de pedágios" (Configurações › Rotas). URL padrão no app:
`https://raw.githubusercontent.com/Lu-a-png/giro-dados/main/pedagios.csv`

Formato: CSV com cabeçalho `id_praca,praca,tipo,rodovia,uf,municipio,km,
sentidos_cobrados,concessao,esfera,orgao_regulador,situacao,
url_tarifa_oficial,latitude,longitude,fonte,atualizado_em,observacao,
tarifa_automovel_centavos,multiplicador_categoria2,fonte_tarifa,
data_coleta_tarifa`. O app valida cabeçalho, mínimo de 50 praças e data
antes de substituir a base embutida; falha mantém a atual.

Fontes: praças da base aberta Sem Parar (CC BY 4.0, dados ANTT/ARTESP);
tarifas de MG coletadas das tabelas/atos oficiais ANTT (federais) e
ARTEMIG/concessionárias (estaduais) em 14/12/2026, com fonte e data por
concessão nas colunas `fonte_tarifa`/`data_coleta_tarifa`.

`versao.json` é o arquivo público de versão que o Giro lê ao iniciar
(`versionCode`, `versionName`, `novidades`, `linkApk`). Para publicar
uma atualização: publique o APK como asset de uma Release pública deste repositório
com o nome fixo `Giro.apk` (link estável releases/latest/download/Giro.apk) e atualize o `versao.json` — o card "Nova atualização
disponível" aparece na home e o botão abre o link.
