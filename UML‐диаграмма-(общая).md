Нажмите правой кнопкой мыши и выберите "Открыть в новой вкладке"

<img width="1293" height="2440" alt="image" src="https://github.com/user-attachments/assets/10aa3e3c-e16d-4341-80a6-4ba548dd314c" />


@startuml

autonumber
skinparam maxMessageSize 200
skinparam ParticipantPadding 50

title Регистрация с подтверждением email и последующий вход

actor "Пользователь" as u
participant Frontend as f
participant Backend as b
participant Keycloak as k
database DB as d
participant "MailService" as mail

u -> f: нажимает на кнопку "Зарегистрироваться"
activate f
f --> u: отображение страницы регистрации
u -> f: вводит имя, фамилию, email, пароль, отмечает чекбокс согласия, \nкликает "Продолжить"
f --> f : "мягкая" валидация на фронте

note right of f
поля не пустые
<=3 символа
email - латиница + доп. символы
пароли совпадают
чекбокс согласия отмечен
end note

f -> b: POST / имя, фамилия, email, пароль
activate b

alt #MintCream Валидация успешна\nи email свободен
b -> d : cохраняет пользователя в БД со статусом "Не подтверждён" и хранит токен
activate d
d --> b: успешно сохранён

b -> mail : отправить письмо:\nemail + ссылка\nhttps://study.com/verify?token=...

activate mail
mail --> b : OK
deactivate mail
b --> f : 201 Created\n"Проверьте email"
f --> u : показать сообщение:\n"Подтвердите регистрацию по ссылке в письме"

else #LavenderBlush Ошибка: email занят / БД недоступна / валидация
  b --> f : 400 или 500
deactivate d
  deactivate b
  f --> u : отобразить ошибки формы
  deactivate f

end

== Подтверждение по ссылке ==

u -> f : переходит по ссылке\n/verify?token=abc123
activate f
f -> b : GET /verify?token=abc123
activate b

b -> d : найти запись по token
activate d
d --> b : пользователь {email, hashedPassword, status, token, createdAt} (или null)
deactivate d

alt #MintCream Токен найден\nи не истёк (TTL ≤ 24h)
  
b -> k : создать пользователя в Keycloak\n(email, пароль из БД)
 activate k
  k --> b : OK (пользователь создан, emailVerified=true)
  deactivate k

b -> d : обновить статус → "подтверждён"\nудалить/invalidate токен
  activate d
  d --> b : OK
  deactivate d
  b --> f : 302 Redirect → /welcome
  f --> u : отображение страницы\n"Аккаунт подтверждён!"
else #LavenderBlush Токен отсутствует,\nнедействителен или истёк. Пользователь не найден / не подтверждён
  b --> f : 400, 401, 403
  deactivate b
f --> u : страница ошибки с текстом ошибки
deactivate f
end

== Вход на сайт зарегистрированного пользователя ==

u -> f : заходит на главную страницу сайта
activate f
f --> u : отображение страницы авторизации
deactivate f

u -> f : вводит email и пароль, нажимает на кнопку "Войти"

activate f
f --> f : "мягкая" валидация формы
note right of f
поля не пустые
<=3 символа
email - латиница + доп. символы
пароли совпадают
чекбокс согласия отмечен
end note

f -> b : POST / email и пароль

activate b
b --> b : валидация входных параметров (формат email, сложность пароля и т.д.)

alt #MintCream Валидация успешна,\n пользователь сохранён в БД
b -> k : запрос на проверку прав доступа
activate k

k --> k : полная валидация email и пароля
k --> b: выдача токена
deactivate k
b -> d : проверяет, сохранён ли пользователь в БД
activate d

d --> b : OK
deactivate d
b --> f : 200 OK
f --> u : отображение главной страницы

else #LavenderBlush Пользователь не найден / БД недоступна
 b --> f : 400 или 500
  deactivate b
f --> u : страница ошибки с текстом ошибки
deactivate f
end

@enduml

