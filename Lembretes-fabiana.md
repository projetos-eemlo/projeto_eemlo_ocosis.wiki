SELECT 
    TABLE_SCHEMA AS `Banco de Dados`,
    TABLE_NAME AS `Tabela`,
    COLUMN_NAME AS `Coluna`,
    DATA_TYPE AS `Tipo de Dado`,
    COLUMN_TYPE AS `Detalhes`,
    IS_NULLABLE AS `Permite Nulo`,
    COLUMN_KEY AS `Chave`
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'seu_banco_de_dados_aqui';
