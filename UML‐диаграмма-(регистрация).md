
<img width="996" height="1001" alt="image" src="https://github.com/user-attachments/assets/ae9eba0d-ce62-4d78-a6a3-b6a9d852de3c" />

@startuml
autonumber
skinparam maxMessageSize 200
skinparam ParticipantPadding 40 

title Регистрация пользователя

actor "Пользователь" as User
participant Frontend as f
participant Backend as b
control Keycloak as k
database DB as d

' === РЕГИСТРАЦИЯ ===
User -> f: нажимает на кнопку "Зарегистрироваться"
f --> User: отображение страницы регистрации
User -> f: вводит имя, фамилию, email, пароль, отмечает чекбокс согласия, \nкликает "Продолжить"
f --> f : валидация на фронте
note right of f
  - поля не пустые
  - >=3 символа
  - email - латиница + доп. символы
  - пароли совпадают
  - чекбокс согласия отмечен
end note

f -> b: имя, фамилия, email, пароль
b -> k : запрос на получение токенов
k --> k : валидация входных данных

alt #MintCream Валидация успешна

k --> b : передача access_token, refresh_token
note left: время жизни\n access_token - 5 часов
note right: время жизни\n refresh_token -7 дней
b -> d: создаётся запись в таблице\n users
b --> f : передача access_token, refresh_token
f --> User: отображение сайта
note left of f: пользователь теперь\n зарегистрирован

else #LavenderBlush Есть ошибки
  k --> b: список ошибок
  b --> f: список ошибок
  f --> User: подсвечивает поля, показывает тексты ошибок
end
@enduml