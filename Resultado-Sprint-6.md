## Período

**Data de Início**: 12 de Novembro de 2017

**Data de Término**: 18 de Novembro de 2017

**Duração**: 7 dias

**Pontos Planejados**: 53 pontos

**Pontos Entregues**: 48 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|US23|Selecionar sintomas dos pacientes com idade entre 3 anos a 10 anos|3 pontos|**Finzaliza**|
|US28|Implementar machine learning (3 anos a 10 anos)|5 pontos|**Finzaliza**|
|US39|Refatorar Fila de Pacientes - Atendente ou Administrador|3 pontos|Parcialmente entregue|
|TS11|Configurar ambiente para deploy automático|8 pontos|**Finzaliza**|
|TS12|Deploy contínuo|8 pontos|**Finzaliza**|
|TS13|Integrar fontend e backend do machine learning|13 pontos|Parcialmente entregue|
|TS14|Refatorar método de Cadastro|13 pontos|**Finzaliza**|
|TS15|Refatorar código para seguir a folha de estilo|3 pontos|**Finzaliza**|
|TS16|Refatorar machine learning|8 pontos|**Finzaliza**|
### 1.2. Burndown

![Burndown](images/sprint_6/burn6.png)

### 1.3. Velocity

Sprint 0 = 9.

Sprint 1 = 47.

Sprint 2 = 34.

Sprint 3 = 34.

Sprint 4 = 55.

Sprint 5 = 53.

Sprint 6 = 48.

Dessa forma, considerando a média das sprints, o velocity da equipe é (9 + 47 + 34 + 34 + 55 + 53 + 48) / 7 = 40.

### 1.4. EVM

![EVM1](images/sprint_6/EVMs6.png)

![EVM2](images/sprint_6/EVMs6_.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![coveralls](images/sprint_6/coveralls_s6.png)


* A cobertura de testes, teve uma queda mais uma vez devido a mais métodos de Machine Learning criados, e como explicado anteriormente estes necessitam um estudo a parte para sua realização.

#### 1.5.2. Duplicidade de Código

[Relatório de duplicidade](images/codeClimate_s5.png)

* A duplicidade cresceu astronomicamente devido principalmente aos atributos das tabelas utilizadas para o machine learning que possuem atributos iguais.

#### 1.5.3. Complexidade Ciclomátrica

```python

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
apps/risk_rating/forms.py
    C 10:0 ClinicalState_28dForm - A
    C 27:0 ClinicalState_29d_2mForm - A
    C 44:0 ClinicalState_2m_3yForm - A
    C 61:0 ClinicalState_10yMoreForm - A
    C 84:0 ClinicalState_3y_10yForm - A
apps/risk_rating/models.py
    C 4:0 ClinicalState_28d - A
    C 183:0 ClinicalState_29d_2m - A
    C 356:0 ClinicalState_2m_3y - A
    C 517:0 ClinicalState_10yMore - A
    C 834:0 ClinicalState_3y_10y - A
apps/users/views.py
    F 211:0 specify_age_range - B
    F 64:0 home - B
    F 131:0 trigger_ml - B
    F 166:0 define_patient_classification - A
    F 237:0 register_patient - A
    F 40:0 login_view - A
    F 182:0 check_patient_problem - A
    F 199:0 sign_up_profile - A
    F 252:0 queue_patient - A
    F 309:0 edit_patient - A
    F 278:0 edit_accounts_view - A
    F 298:0 remove_register - A
    F 330:0 show_patient_view - A
    F 36:0 landing_page - A
    F 191:0 logout_view - A
    F 229:0 calculate_age_range - A
    F 272:0 manage_accounts_view - A
    F 286:0 staff_remove - A
    F 292:0 patient_remove - A
    F 341:0 get_under_28_symptoms - A
    F 378:0 get_29d_2m_symptoms - A
    F 415:0 get_2m_3y_symptoms - A
    F 450:0 get_3y_10y_symptoms - A
    F 509:0 get_10y_more_symptoms - A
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
apps/users/admin.py
    M 21:4 UserCreationForm.clean_password2 - A
    C 10:0 UserCreationForm - A
    M 29:4 UserCreationForm.save - A
    C 38:0 UserChangeForm - A
    M 49:4 UserChangeForm.clean_password - A
    C 56:0 UserAdmin - A
apps/users/tests.py
    M 215:4 TestUsers.test_edit_patient_form - A
    M 111:4 TestUsers.test_sign_up_has_form - A
    M 304:4 TestUsers.test_remove_object - A
    M 93:4 TestUsers.test_sign_up_post - A
    M 100:4 TestUsers.test_sign_up_post_patient - A
    M 123:4 TestUsers.test_sign_up_post_redirect - A
    M 133:4 TestUsers.test_sign_up_patient_post_redirect - A
    M 183:4 TestUsers.test_has_perm - A
    M 202:4 TestUsers.test_registered_patient_view - A
    M 240:4 TestUsers.test_edit_patient_post_valid_data - A
    M 293:4 TestUsers.test_manage_accounts_view - A
    M 325:4 TestUsers.test_unauthorized_status_code - A
    M 335:4 TestUsers.test_valid_age_range_1 - A
    M 350:4 TestUsers.test_home_patient_list - A
    C 7:0 TestUsers - A
    M 16:4 TestUsers.test_home - A
    M 20:4 TestUsers.test_login_view - A
    M 27:4 TestUsers.test_login_view_for_user - A
    M 35:4 TestUsers.test_login_view_user_do_not_exists - A
    M 41:4 TestUsers.test_logout_view - A
    M 49:4 TestUsers.test_get_route - A
    M 57:4 TestUsers.test_get_route_logged - A
    M 67:4 TestUsers.test_sign_up_template - A
    M 148:4 TestUsers.test_home_view - A
    M 165:4 TestUsers.test_create_user - A
    M 169:4 TestUsers.test_create_super_user - A
    M 173:4 TestUsers.test_user_get_full_name - A
    M 178:4 TestUsers.test_get_short_name - A
    M 190:4 TestUsers.test_is_admin - A
    M 194:4 TestUsers.test_is_not_admin - A
    M 198:4 TestUsers.test__str__ - A
    M 230:4 TestUsers.test_edit_patient_invalid_cpf - A
    M 254:4 TestUsers.test_edit_patient_post_invalid_data - A
    M 270:4 TestUsers.test_edit_patient_is_update_data - A
    M 283:4 TestUsers.test_edit_accounts_view - A
    M 363:4 TestUsers.test_rate_patient_age_range_1 - A
    M 376:4 TestUsers.test_rate_patient_age_range_2 - A
    M 389:4 TestUsers.test_rate_patient_age_range_3 - A
    M 402:4 TestUsers.test_rate_patient_age_range_5 - A
    M 155:4 TestUsers.default_user_data - A

```

* A complexidade ciclomática está a um nível bom em geral, a maioria dos métodos recebeu a excelente nota A. Alguns outros receberam notas menores porém ainda estão a níveis aceitáveis.

#### 1.5.4. Densidade de Comentários

```python

apps/users/tests.py
    LOC: 413
    LLOC: 296
    SLOC: 322
    Comments: 12
    Single comments: 13
    Multi: 18
    Blank: 60
    - Comment Stats
        (C % L): 3%
        (C % S): 4%
        (C + M % L): 7%
apps/users/views.py
    LOC: 567
    LLOC: 255
    SLOC: 442
    Comments: 14
    Single comments: 17
    Multi: 37
    Blank: 71
    - Comment Stats
        (C % L): 2%
        (C % S): 3%
        (C + M % L): 9%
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
apps/risk_rating/forms.py
    LOC: 106
    LLOC: 26
    SLOC: 80
    Comments: 1
    Single comments: 1
    Multi: 15
    Blank: 10
    - Comment Stats
        (C % L): 1%
        (C % S): 1%
        (C + M % L): 15%
apps/risk_rating/models.py
    LOC: 1128
    LLOC: 191
    SLOC: 936
    Comments: 4
    Single comments: 4
    Multi: 0
    Blank: 188
    - Comment Stats
        (C % L): 0%
        (C % S): 0%
        (C + M % L): 0%
apps/risk_rating/tests.py
    LOC: 0
    LLOC: 0
    SLOC: 0
    Comments: 0
    Single comments: 0
    Multi: 0
    Blank: 0
    - Comment Stats
        (C % L): 0%
        (C % S): 0%
        (C + M % L): 0%
```

* A densidade de comentários está longe de ser a ideal, há planos para refatoramento na próxima sprint.


#### 1.5.5. Violações à Folha de Estilo

* Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* Aumento no conhecimento da tecnologia e na metodologia.
* As histórias foram entregues mais cedo.
* Melhoria na qualidade do código.

### 2.2. Pontos Negativos

* Pouco pareamento.
* Dependência entre histórias
* Histórias muito curtas
* Falta de tempo decorrente de outras matérias.

### 2.3. A melhorar

* Aumentar a comunicação entre as duplas de pareamento.
* Granularizar commits.
* Melhorar os planejamentos das histórias.
