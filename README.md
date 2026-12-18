# Telessaúde | Capacitações das equipes

Demonstração independente, inspirada na separação de perfis, cadastros e auditoria do iNOVA Educa. Não é um sistema institucional implantado. Abra `index.html` para testar sem instalação. Use apenas dados fictícios.

## Roteiro de demonstração

1. Entre como **Coordenação do projeto**. Em **Equipes**, cadastre uma equipe e uma pessoa com cargo, identificação interna e lotação. A auditoria registra as alterações.
2. Troque para **Gestor de capacitação**. Cadastre uma ação com tipo, área, gestor, modalidade e público. Selecione pessoas individualmente ou adicione uma equipe inteira. Consulte a agenda.
3. Edite a ação para **Realizada** e confirme a data, a carga horária e as presenças. O cancelamento exige justificativa. A referência de evidência é um campo de texto, não um upload.
4. Troque para uma pessoa presente. Em **Minhas capacitações**, registre uma avaliação com notas de 1 a 5 e comentário opcional. Cada pessoa tem uma avaliação por ação, que pode ser revisada. O gestor também pode registrar uma resposta na demonstração.
5. Volte à Coordenação. Em **Painel**, combine os filtros e compare resultados por tipo, área ou gestor. Consulte o histórico individual e a auditoria.

## Dados e indicadores

| Registro | Campos e vínculos |
|---|---|
| Equipe | Nome, polo e responsável |
| Pessoa | Nome, cargo/função, código, equipe, e-mail opcional e situação |
| Capacitação | Ação/meta, tipo, área, gestor, modalidade, situação, datas, horas, público e presenças |
| Avaliação | Capacitação, pessoa presente, conteúdo, aplicabilidade, satisfação e comentário |
| Auditoria | Data, conta de demonstração, operação e identificação textual do registro |

- Previstas: mês da data planejada, excluindo canceladas. Realizadas: mês da data de realização.
- Adesão: presenças ÷ pessoas previstas nas capacitações realizadas no recorte. Uma pessoa pode contar em mais de uma ação.
- Cobertura: pessoas ativas distintas com presença ÷ pessoas ativas no universo selecionado por equipe. Filtros da ação restringem o numerador.
- HHT: soma de carga horária × participantes, com datas e públicos próprios para previsto e realizado.
- Avaliação: médias das respostas válidas por critério. Taxa de resposta: avaliações ÷ presenças. Não mede eficácia.

## Publicação e limites

Em um repositório **separado**, envie `index.html` e este README à raiz de `main`. No GitHub, abra **Settings > Pages**, escolha **Deploy from a branch**, selecione **main / (root)** e salve. Confirme a URL exibida pelo GitHub antes de compartilhar.

O projeto é estático. Não tem backend, login institucional, sincronização, autorização real nem trilha de auditoria inviolável. As contas e os perfis simulam telas, não protegem dados. O navegador mantém alterações em armazenamento local; os CSV de pessoas e capacitações são exportações parciais, não backups. Não use dados reais. Antes de implantação, valide perfis, categorias e indicadores com a coordenação do projeto e defina armazenamento e autenticação institucionais.
