# Knowledge

Sistema para cadastro e organização de usuários, categorias e artigos

# Comandos Knex para criação das migrations

knex migrate:make create_table_users
knex migrate:make create_table_categories
knex migrate:make create_table_articles

knex migrate:make add_deleted_at_table_users

# Comandos postgresql # - Acessar o banco de dados pelo terminal

docker exec -it postgresdb psql -U postgres knowledge
