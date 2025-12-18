<img width="884" height="744" alt="image" src="https://github.com/user-attachments/assets/4cc8d0a6-0dbe-4d90-aaee-477673690c3f" />

@startuml
autonumber
skinparam maxMessageSize 200
skinparam ParticipantPadding 40 

title Авторизация пользователя

actor User as u
participant Frontend as f
participant Backend as b
control Keycloak as k

u -> f : заходит на главную страницу сайта
f --> u : отображение страницы авторизации
u -> f : вводит email и пароль, нажимает на кнопку "Войти"

f --> f : "мягкая" валидация на фронте
note right of f
  - поля не пустые
  - >=3 символа
  - email - латиница + доп. символы
  - пароли совпадают
  - чекбокс согласия отмечен
end note

f -> b : email и пароль
b -> k : запрос на получение токенов
k --> k : полная валидация email и пароля

alt #MintCream Валидация успешна
k --> b : передача access_token, refresh_token
note left: время жизни\n access_token - 5 часов
note right: время жизни\n refresh_token -7 дней
b --> f : передача access_token, refresh_token 200 ОК
f --> u: отображение сайта
note left of f: пользователь теперь\n авторизован

else #LavenderBlush Есть ошибки
  k --> b: refresh-токен не валиден
  b --> f: refresh-токен не валиден 401 Unauthorized
end
@enduml