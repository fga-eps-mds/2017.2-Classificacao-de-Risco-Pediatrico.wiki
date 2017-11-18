## Período

**Data de Início**: 12 de Novembro de 2017

**Data de Término**: 18 de Novembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 53 pontos

**Pontos Entregues**: 53 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US22|Selecionar sintomas dos pacientes com idades entre 2 meses e 3 anos|3 pontos|**Finzaliza**|
|US23|Selecionar sintomas dos pacientes com idade entre 3 e 10 anos|3 pontos|Parcialmente entregue|
|US24|Selecionar sintomas dos pacientes com idade acima de 10 anos|3 pontos|**Finzaliza**|
|US27|Implementar machine learning (2 meses a 3 anos)|8 pontos|**Finzaliza**|
|US28|Implementar machine learning(3 anos a 10 anos) |5 pontos|Parcialmente entregue|
|US29|Implementar machine learning (acima de 10 anos)|5 pontos|**Finzaliza**|
|US34|Refatorar Layout da Lista de Pacientes Não Classificados|5 pontos|**Finzaliza**|
|US35|Refatorar Landing Page|8 pontos|**Finzaliza**|
|US36|Refatorar Cadastro de pacientes|8 pontos|**Finzaliza**|
|US37|Refatorar Cadastro de Usuário|8 pontos|**Finzaliza**|
|US38|Refatorar Sidebar|5 pontos|**Finzaliza**|

### 1.2. Burndown

![Burndown](https://i.imgur.com/qw4pJR2.png)

### 1.3. Velocity

Sprint 0 = 9.

Sprint 1 = 47.

Sprint 2 = 34.

Sprint 3 = 34.

Sprint 4 = 55.

Sprint 5 = 53.

Dessa forma, considerando a média das sprints, o velocity da equipe é (9 + 47 + 34 + 34 + 55 + 53) / 6 = 38,7.

### 1.4. EVM

![EVM2](images/evm_s5_tabela.png)
![EVM1](images/evm_s5_grafico.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![Coveralls0](images/coveralls_s5.png)


* A cobertura de testes, teve uma queda mais uma vez devido a mais métodos de Machine Learning criados, e como explicado anteriormente estes necessitam um estudo a parte para sua realização.

#### 1.5.2. Duplicidade de Código

[Relatório de duplicidade](images/codeClimate_s5.png)

* A duplicidade cresceu astronomicamente devido principalmente aos atributos das tabelas utilizadas para o machine learning que possuem atributos iguais.

#### 1.5.3. Complexidade Ciclomátrica

```python

apps/users/tests.py
    M 212:4 TestUsers.test_edit_patient_form - A
    M 105:4 TestUsers.test_sign_up_has_form - A
    M 87:4 TestUsers.test_sign_up_post - A
    M 94:4 TestUsers.test_sign_up_post_patient - A
    M 117:4 TestUsers.test_sign_up_post_redirect - A
    M 127:4 TestUsers.test_sign_up_patient_post_redirect - A
    M 199:4 TestUsers.test_registered_patient_view - A
    M 237:4 TestUsers.test_edit_patient_post_valid_data - A
    M 290:4 TestUsers.test_manage_accounts_view - A
    M 301:4 TestUsers.test_staff_remove - A
    M 314:4 TestUsers.test_unauthorized_status_code - A
    M 324:4 TestUsers.test_valid_age_range_1 - A
    C 7:0 TestUsers - A
    M 16:4 TestUsers.test_home - A
    M 20:4 TestUsers.test_login_view - A
    M 27:4 TestUsers.test_login_view_for_user - A
    M 35:4 TestUsers.test_login_view_user_do_not_exists - A
    M 41:4 TestUsers.test_logout_view - A
    M 49:4 TestUsers.test_get_route - A
    M 57:4 TestUsers.test_get_route_logged - A
    M 67:4 TestUsers.test_sign_up_template - A
    M 142:4 TestUsers.test_home_view - A
    M 159:4 TestUsers.test_create_user - A
    M 163:4 TestUsers.test_create_super_user - A
    M 167:4 TestUsers.test_user_get_full_name - A
    M 172:4 TestUsers.test_get_short_name - A
    M 177:4 TestUsers.test_has_perm - A
    M 182:4 TestUsers.test_has_module_perms - A
    M 187:4 TestUsers.test_is_admin - A
    M 191:4 TestUsers.test_is_not_admin - A
    M 195:4 TestUsers.test__str__ - A
    M 227:4 TestUsers.test_edit_patient_invalid_cpf - A
    M 251:4 TestUsers.test_edit_patient_post_invalid_data - A
    M 267:4 TestUsers.test_edit_patient_is_update_data - A
    M 280:4 TestUsers.test_edit_accounts_view - A
    M 149:4 TestUsers.default_user_data - A
apps/users/views.py
    F 204:0 specify_age_range - B
    F 61:0 home - B
    F 124:0 trigger_ml - A
    F 159:0 define_patient_classification - A
    F 230:0 register_patient - A
    F 37:0 login_view - A
    F 175:0 check_patient_problem - A
    F 192:0 sign_up_profile - A
    F 245:0 queue_patient - A
    F 293:0 edit_patient - A
    F 271:0 edit_accounts_view - A
    F 314:0 show_patient_view - A
    F 33:0 landing_page - A
    F 184:0 logout_view - A
    F 222:0 calculate_age_range - A
    F 265:0 manage_accounts_view - A
    F 279:0 staff_remove - A
    F 286:0 patient_remove - A
    F 325:0 get_under_28_symptoms - A
    F 362:0 get_29d_2m_symptoms - A
    F 399:0 get_2m_3y_symptoms - A
    F 434:0 get_10y_more_symptoms - A
apps/risk_rating/ml_classifier.py
    M 38:4 MachineLearning.read_csv - A
    C 5:0 MachineLearning - A
    M 7:4 MachineLearning.__init__ - A
    M 15:4 MachineLearning.classify_patient - A
    M 19:4 MachineLearning.calc_probabilities - A
    M 23:4 MachineLearning.random_forest - A
    M 29:4 MachineLearning.train_the_classifier - A
    M 34:4 MachineLearning.feature_importance - A
    M 55:4 MachineLearning.get_target_names - A
apps/users/forms.py
    C 7:0 RegistrationStaffForm - A
    C 14:0 RegistrationPatientForm - A
    C 22:0 EditPatientForm - A
apps/users/models.py
    C 7:0 UserManager - A
    M 8:4 UserManager.create_user - A
    M 25:4 UserManager.create_superuser - A
    C 50:0 Staff - A
    M 117:4 Staff.get_full_name - A
    M 121:4 Staff.get_short_name - A
    M 125:4 Staff.__str__ - A
    M 128:4 Staff.has_perm - A
    M 131:4 Staff.has_module_perms - A
    M 134:4 Staff.is_staff - A
    C 139:0 Patient - A
apps/risk_rating/models.py
    C 4:0 ClinicalState_28d - A
    C 183:0 ClinicalState_29d_2m - A


```

* A complexidade ciclomática está a um nível bom em geral, a maioria dos métodos recebeu a excelente nota A. Alguns outros receberam notas menores porém ainda estão a níveis aceitáveis.

#### 1.5.4. Densidade de Comentários

```python

apps/users/tests.py
    LOC: 337
    LLOC: 236
    SLOC: 265
    Comments: 10
    Single comments: 10
    Multi: 18
    Blank: 44
    - Comment Stats
        (C % L): 3%
        (C % S): 4%
        (C + M % L): 8%
apps/users/views.py
    LOC: 492
    LLOC: 247
    SLOC: 383
    Comments: 7
    Single comments: 7
    Multi: 33
    Blank: 69
    - Comment Stats
        (C % L): 1%
        (C % S): 2%
        (C + M % L): 8%
apps/risk_rating/ml_classifier.py
    LOC: 57
    LLOC: 40
    SLOC: 43
    Comments: 3
    Single comments: 3
    Multi: 0
    Blank: 11
    - Comment Stats
        (C % L): 5%
        (C % S): 7%
        (C + M % L): 5%
apps/users/forms.py
    LOC: 27
    LLOC: 15
    SLOC: 20
    Comments: 1
    Single comments: 1
    Multi: 0
    Blank: 6
    - Comment Stats
        (C % L): 4%
        (C % S): 5%
        (C + M % L): 4%
apps/users/models.py
    LOC: 272
    LLOC: 72
    SLOC: 217
    Comments: 5
    Single comments: 4
    Multi: 6
    Blank: 45
    - Comment Stats
        (C % L): 2%
        (C % S): 2%
        (C + M % L): 4%
apps/risk_rating/models.py
    LOC: 831
    LLOC: 140
    SLOC: 684
    Comments: 4
    Single comments: 4
    Multi: 0
    Blank: 143
    - Comment Stats
        (C % L): 0%
        (C % S): 1%
        (C + M % L): 0%
```

* A densidade de comentários está longe de ser a ideal, há planos para refatoramento na próxima sprint.


#### 1.5.5. Violações à Folha de Estilo

* Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* A maioria das histórias planejadas puderam ser fizalizadas
* História dividas de sprints anteriores foram pagas
* Maior entendimento com cliente
* Métricas atualizadas na wiki

### 2.2. Pontos Negativos

* Dependência entre histórias
* Grande discrepância de commits

### 2.3. A melhorar

* Aumentar a idepêndencia entre as histórias
* Granularizar commits
