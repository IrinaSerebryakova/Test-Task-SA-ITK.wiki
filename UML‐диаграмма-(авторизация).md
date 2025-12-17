
<img width="826" height="625" alt="image" src="https://github.com/user-attachments/assets/4278458d-f251-4573-969a-71d29442777a" />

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
k --> b : передача access_token, refresh_token
note left: время жизни\n access_token - 5 часов
note right: время жизни\n refresh_token -7 дней
b --> f : передача access_token, refresh_token
f --> u: отображение сайта
note left of f: пользователь теперь\n авторизован

@enduml