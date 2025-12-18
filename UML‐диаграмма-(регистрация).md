<img width="963" height="884" alt="image" src="https://github.com/user-attachments/assets/c8790e32-cc67-4a6c-825d-95a0fe263a7b" />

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

' === РЕГИСТРАЦИЯ ===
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