# Регистрация аккаунтов

Для частичной нейтрализации исходящих от мошенников и прочихх недружественных акторов угроз, рекомендуется:

- Регистрироваться на ресурсах с приемлемой репутацией.

- Использовать выделенные аккаунты и ключи (SSH, OpenPGP, и прочие) для разных задач.

- Использовать нейтральные имена, не содержащие личных данных.

- При необходимости привязки аккаунтов к внешним системам (почте, номеру телефона, OAuth и OpenID провайдерам), использовать наименее опасные (наиболее доверенные) альтернативы.

- Генерировать уникальные пароли, например с [xkcdpass](https://github.com/redacted/XKCD-password-generator/).

- Ограничивать публикуемую информацию через настройки, не публиковать личные данные сверх необходимых.

- Следовать прочим практикам самозащиты, описанным в [EFF Surveillance Self-Defense](https://ssd.eff.org/ru/).

В частности, на GitHub стоит обратить внимание на:

- "Settings", "Public profile", "Contributions & activity", "Make profile private and hide activity".

- "Settings", "Emails", "Keep my email addresses private".

На Codeberg и прочих Forgejo:

- "Settings", "User visibility" - "Limited", "Hide activity from profile page".

При использовании Git, бывает полезно завести отдельного системного пользователя, или устанавливать имя и почтовый адрес для отдельных репозиториев, и завести отдельный ключ для них:

```
git config set user.name foo
git config set user.email foo@example.com

# Generate and set a dedicated SSH key
ssh-keygen -f ~/.ssh/id_ed25519_foo -C foo@example.com
git config --local core.sshCommand "/usr/bin/ssh -o IdentitiesOnly=yes -i /home/me/.ssh/id_ed25519_foo"

# To clone a new repository, use:
git clone -c core.sshCommand="/usr/bin/ssh -i /home/me/.ssh/id_ed25519_foo" git@github.com:foo/bar.git
```

На LibraryThing:

- "Home", "Profile", "Edit Profile", отключить "Make venues favorited public" и "Make venues visited public"
- "Home", "Profile", "Edit Profile", "Account Settings": "Private catalog" и прочие настройки.
