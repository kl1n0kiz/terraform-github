# terraform-github
Terraform-проект: репозиторий GitHub, защита ветки `main`, коллаборатор и webhook (провайдер `integrations/github`).

## Запуск
1. `cp terraform.tfvars.example terraform.tfvars` и заменить заглушки своими значениями.
2. Задать токен (classic, `public_repo`): `read -r -s 'GITHUB_TOKEN?GitHub token: '; export GITHUB_TOKEN`
3. `terraform init`
4. `terraform plan -out=lab.tfplan`, проверить план
5. `terraform apply lab.tfplan`

Клонирование репозитория не восстанавливает state: для существующей инфраструктуры нужен импорт или сохранение state отдельно.
