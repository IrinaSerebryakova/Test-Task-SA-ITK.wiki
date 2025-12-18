<img width="960" height="914" alt="image" src="https://github.com/user-attachments/assets/e10e3d3c-8a0f-42a5-8be7-2963253b3a67" />

@startuml

autonumber

skinparam maxMessageSize 200

skinparam ParticipantPadding 40 

title Регистрация пользователя

actor "Пользователь" as u

participant Frontend as f

participant Backend as b

control Keycloak as k

database DB as d

u -> f: нажимает на кнопку "Зарегистрироваться"

f --> u: отображение страницы регистрации

u -> f: вводит имя, фамилию, email, пароль, отмечает чекбокс согласия, \nкликает "Продолжить"

f --> f : "мягкая" валидация на фронте

note right of f

  - поля не пустые

  - >=3 символа

  - email - латиница + доп. символы

  - пароли совпадают

  - чекбокс согласия отмечен

end note

f -> b: имя, фамилия, email, пароль

b -> k : запрос на получение токенов

k --> k : полная валидация входных данных

alt #MintCream Валидация успешна

k --> b : передача access_token, refresh_token

note left: время жизни\n access_token - 5 часов

note right: время жизни\n refresh_token -7 дней

b -> d: создаётся запись в таблице\n users

b --> f : передача access_token, refresh_token 200 ОК

note right of f: пользователь теперь\n зарегистрирован

f --> u: отображение сайта

end

@enduml