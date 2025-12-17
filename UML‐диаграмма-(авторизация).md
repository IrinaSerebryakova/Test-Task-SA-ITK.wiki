
<img width="884" height="744" alt="image" src="https://github.com/user-attachments/assets/cd626595-eaab-4bba-9ee0-e94c6da5694d" />


@startuml
autonumber
skinparam maxMessageSize 200
skinparam ParticipantPadding 40 

title Авторизация пользователя

actor User as u
participant Frontend as f
participant Backend as b
control Keycloak as k

u -> f : нажимает на кнопку "Войти"
f --> u : отображение страницы авторизации
u -> f : вводит email и пароль
f -> b : email и пароль
b -> k : запрос на получение токенов
k --> k : валидация email и пароля

alt #MintCream Валидация успешна
k --> b : передача access_token, refresh_token
note left: время жизни\n access_token - 5 часов
note right: время жизни\n refresh_token -7 дней
b --> f : передача access_token, refresh_token
f --> u: отображение сайта
note left of f: пользователь теперь\n авторизован

else #LavenderBlush Есть ошибки
  k --> b: refresh-токен не валиден
  b --> f: refresh-токен не валиден 401 Unauthorized
end
@enduml