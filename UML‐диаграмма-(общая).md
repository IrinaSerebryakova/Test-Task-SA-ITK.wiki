@startuml

autonumber
skinparam maxMessageSize 200
skinparam ParticipantPadding 50

title Регистрация, аутентификация и авторизация пользователя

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

b -> d : проверить наличие пользователя в БД
activate d
d --> b : пользователь (или null)
deactivate d

b -> k : создать пользователя
activate k
k --> k : полная валидация email и пароля
k --> b: токены пользователя
deactivate k

alt #MintCream Токен найден\nи не истёк (TTL ≤ 24h)
  b -> d : обновить статус → "подтверждён"\nудалить/invalidate токен
  activate d
  d --> b : OK
  deactivate d
  b --> f : 302 Redirect → /welcome
  f --> u : отображение страницы\n"Аккаунт подтверждён!"
else #LavenderBlush Токен отсутствует,\nнедействителен или истёк
  b --> f : 400 Bad Request\n"Ссылка недействительна"
  f --> u : страница ошибки:\n"Срок действия ссылки истёк"
else #LavenderBlush Пользователь не найден / не подтверждён
 b --> f : 403 Forbidden\n"Аккаунт не подтверждён"
  deactivate b
f --> u : страница ошибки:\n"Аккаунт не подтверждён"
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

@enduml

