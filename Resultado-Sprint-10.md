## Período

**Data de Início**: 09 de Novembro de 2017

**Data de Término**: 14 de Dezembro de 2017

**Duração**: 5 dias

**Pontos Planejados**: 18 pontos

**Pontos Entregues**: 52 pontos

## 1. Revisão

### 1.1. Histórias

|ID |Nome|Pontuação|Entrega|
|:-:|:--:|:-------:|:-----:|
|TS23|Corrigir Layout|5 pontos| Entregue |
|US13|Filtrar estatísticas pessoais - Atendente| 13 pontos| Entregue |
|US18|Filtrar visualização de histórico de funcionário|5 pontos| Entregue |
|US20|Feedback sobre a classificação - Administrador ou Atendente| 5 pontos| Entregue |
|US16|Responsividade| 8 pontos | Entregue |
|TS18|Realizar testes funcionais das classificações| 8 pontos| Entregue |
|US39|Refatorar fila de pacientes| 8 pontos| Entregue |


### 1.2. Burndown

![Burndown](images/sprint_10/brun10.png)

### 1.3. Velocity

![Velocity](images/sprint_10/velocity10.png)
![Legenda velocity](images/velocity_sub.png)

### 1.4. EVM

![EVM1](images/sprint_10/EVMs10a.png)

![EVM2](images/sprint_10/EVMs10b.png)

### 1.5. Métricas

#### 1.5.1. Cobertura de testes

![Coveralls](images/sprint_10/htmlcov.png)

* <p align = "justify"> A cobertura de testes se encontra em 97%, valor que atende ao exigido na disciplina, que é de 90%.

#### 1.5.2. Duplicidade de Código

[Duplicidade](https://codeclimate.com/github/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/issues?category%5B%5D=duplication&status%5B%5D=&status%5B%5D=open&status%5B%5D=confirmed)

* <p align = "justify"> A duplicidade do código é um dos fatores que mais compromete a manutenibilidade do nosso projeto. Das 35 issues apontadas pelo Code Climate, 25 são relacionadas à duplicidade.
Analisando as issues, é possível perceber que algumas não seriam solucionáveis, como:

Os arquivos 'crp/settings_production.py' e 'crp/settings_homologation.py' são praticamente idênticos. Mas isso é inevitável, já que o atual projeto possui o deploy automático das branches "devel" e "master", e cada uma exige um arquivo settings individual;

Existe uma série de duplicidades nas models, algo que poderia ser solucionado com a realização de herança. Mas isso comprometeria a praticidade de ter os as todos os atributos de cada faixa-etária bem separada.

Apesar disso, equipe reconhece tal indicador como algo que poderia ter sido melhor trabalhado ao longo do desenvolvimento do projeto.

#### 1.5.3. Complexidade Ciclomática

```python

apps/risk_rating/apps.py
    C 4:0 RiskRatingConfig - A
apps/risk_rating/models.py
    C 6:0 Symptoms_28d - A
    C 185:0 ClinicalState_28d - A
    C 200:0 MachineLearning_28d - A
    C 216:0 Symptoms_29d_2m - A
    C 391:0 ClinicalState_29d_2m - A
    C 406:0 MachineLearning_29d_2m - A
    C 422:0 Symptoms_2m_3y - A
    C 585:0 ClinicalState_2m_3y - A
    C 600:0 MachineLearning_2m_3y - A
    C 616:0 Symptoms_3y_10y - A
    C 916:0 ClinicalState_3y_10y - A
    C 931:0 MachineLearning_3y_10y - A
    C 947:0 Symptoms_10yMore - A
    C 1260:0 ClinicalState_10yMore - A
    C 1275:0 MachineLearning_10yMore - A
apps/risk_rating/forms.py
    C 9:0 ClinicalState_28dForm - A
    C 26:0 ClinicalState_29d_2mForm - A
    C 42:0 ClinicalState_2m_3yForm - A
    C 58:0 ClinicalState_3y_10yForm - A
    C 81:0 ClinicalState_10yMoreForm - A
    C 104:0 MachineLearning_28dForm - A
    C 121:0 MachineLearning_29d_2mForm - A
    C 138:0 MachineLearning_2m_3yForm - A
    C 154:0 MachineLearning_3y_10yForm - A
    C 176:0 MachineLearning_10yMoreForm - A                                                                                                                             
apps/risk_rating/tests.py                                                                                                                                               
    C 4:0 TestRiskRating - A                                                                                                                                            
    M 6:4 TestRiskRating.test_app - A                                                                                                                                   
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
apps/risk_rating/migrations/0001_initial.py
    C 9:0 Migration - A
apps/users/admin.py
    M 21:4 UserCreationForm.clean_password2 - A
    C 10:0 UserCreationForm - A
    M 29:4 UserCreationForm.save - A
    C 38:0 UserChangeForm - A
    M 49:4 UserChangeForm.clean_password - A
    C 56:0 UserAdmin - A
apps/users/apps.py
    C 5:0 UsersConfig - A
apps/users/models.py
    C 7:0 UserManager - A
    M 8:4 UserManager.create_user - A
    M 22:4 UserManager.create_superuser - A
    C 47:0 Staff - A
    M 131:4 Staff.get_full_name - A
    M 135:4 Staff.get_short_name - A
    M 139:4 Staff.__str__ - A
    M 142:4 Staff.has_perm - A
    M 145:4 Staff.has_module_perms - A
    M 148:4 Staff.is_staff - A
    C 153:0 Patient - A
    M 318:4 Patient.age_range_verbose - A
    M 321:4 Patient.gender_verbose - A
apps/users/forms.py
    C 8:0 RegistrationStaffForm - A
    C 15:0 RegistrationPatientForm - A
    C 24:0 EditPatientForm - A
apps/users/tests.py
    M 295:4 TestUsersViews.test_show_symptoms - C
    M 363:4 TestUsersViews.test_feed_ml - B
    M 413:4 TestUsersViews.test_staff_history - B
    M 470:4 TestUsersViews.test_graphic_symptoms_view_28d - B
    M 165:4 TestUsersViews.test_edit_patient_form - A
    M 92:4 TestUsersViews.test_sign_up_has_form - A
    M 103:4 TestUsersViews.test_sign_up_post_redirect - A
    M 245:4 TestUsersViews.test_remove_object - A
    C 18:0 TestUsersViews - A
    M 135:4 TestUsersViews.test_registered_patient_view - A
    M 147:4 TestUsersViews.test_register_patient_valid_form - A
    M 188:4 TestUsersViews.test_edit_patient_post_valid_data - A
    M 234:4 TestUsersViews.test_manage_accounts_view - A
    M 267:4 TestUsersViews.test_unauthorized_status_code - A
    M 277:4 TestUsersViews.test_home_patient_list - A
    M 334:4 TestUsersViews.test_rate_patient - A
    M 384:4 TestUsersViews.test_edit_patient_is_valid - A
    M 533:4 TestStaffModel.test_create_user_without_email - A
    M 542:4 TestStaffModel.test_has_perm - A
    M 21:4 TestUsersViews.test_login_view_for_user - A
    M 33:4 TestUsersViews.test_login_view_user_do_not_exists - A
    M 42:4 TestUsersViews.test_get_route - A
    M 50:4 TestUsersViews.test_get_route_logged - A
    M 61:4 TestUsersViews.test_sign_up_template - A
    M 85:4 TestUsersViews.test_sign_up_post_patient - A
    M 113:4 TestUsersViews.test_graphic_symptoms_view - A
    M 156:4 TestUsersViews.test_calculate_age - A
    M 179:4 TestUsersViews.test_edit_patient_invalid_cpf - A
    M 202:4 TestUsersViews.test_edit_patient_post_invalid_data - A
    M 217:4 TestUsersViews.test_edit_patient_is_update_data - A
    M 227:4 TestUsersViews.test_edit_accounts_view - A
    M 325:4 TestUsersViews.generate_all_age_patients - A
    M 357:4 TestUsersViews.test_feed_ml_page - A
    M 378:4 TestUsersViews.test_my_history_view - A
    M 397:4 TestUsersViews.test_classifications_chart - A
    M 403:4 TestUsersViews.create_history_content - A
    M 443:4 TestUsersViews.test_classifications_chart_filter - A
    M 486:4 TestUsersViews.test_my_charts_without_data - A
    M 493:4 TestUsersViews.test_my_charts_with_data - A
    C 502:0 TestStaffModel - A
    M 515:4 TestStaffModel.test_create_user - A
    M 519:4 TestStaffModel.test_create_super_user - A
    M 523:4 TestStaffModel.test_user_get_full_name - A
    M 528:4 TestStaffModel.test_get_short_name - A
    M 549:4 TestStaffModel.test_is_staff_pass - A
    M 553:4 TestStaffModel.test_is_staff_fail - A
    M 557:4 TestStaffModel.test__str__ - A
    C 562:0 TestPatientModel - A
    M 565:4 TestPatientModel.test_age_range_verbose - A
    M 577:4 TestPatientModel.test_gender_verbose - A
    C 582:0 TestUserApp - A
    M 584:4 TestUserApp.test_app - A
    M 80:4 TestUsersViews.create_user_and_login - A
    M 125:4 TestUsersViews.default_user_data - A
    M 451:4 TestUsersViews.create_clinical_states - A
    M 505:4 TestStaffModel.default_user_data - A
apps/users/views.py
    F 145:0 staff_historic - C
    F 228:0 show_symptoms - C
    F 480:0 my_charts - B
    F 189:0 feed_ml - B
    F 65:0 machine_learning - B
    F 262:0 trigger_ml - B
    F 541:0 filter_symptoms_rows - A
    F 333:0 register_patient - A
    F 427:0 classifications_chart - A
    F 41:0 login_view - A
    F 106:0 home - A
    F 303:0 check_patient_problem - A
    F 321:0 sign_up_profile - A
    F 348:0 calculate_age - A
    F 406:0 edit_patient - A
    F 554:0 filter_symptoms_columns - A
    F 375:0 edit_accounts_view - A
    F 395:0 remove_register - A
    F 532:0 get_symptoms - A
    F 37:0 landing_page - A
    F 294:0 define_patient_classification - A
    F 312:0 logout_view - A
    F 365:0 days_of_life - A
    F 369:0 manage_accounts_view - A
    F 383:0 staff_remove - A
    F 389:0 patient_remove - A
    F 467:0 my_history - A
    F 562:0 graphic_symptoms_view - A
    F 576:0 graphic_symptoms_view_28d - A
    F 586:0 graphic_symptoms_view_29d_2m - A
    F 596:0 graphic_symptoms_view_2m_3y - A
    F 606:0 graphic_symptoms_view_3y_10y - A
    F 616:0 graphic_symptoms_view_10y_more - A
    F 626:0 get_under_28_symptoms - A
    F 663:0 get_29d_2m_symptoms - A
    F 700:0 get_2m_3y_symptoms - A
    F 735:0 get_3y_10y_symptoms - A
    F 794:0 get_10y_more_symptoms - A
apps/users/migrations/0002_auto_20171213_2052.py
    C 8:0 Migration - A
apps/users/migrations/0001_initial.py
    C 8:0 Migration - A
features/environment.py
    F 13:0 before_all - A
    F 20:0 after_all - A
features/steps/register-patient.py
    F 5:0 click_register_patient - A
    F 10:0 fill_patient_form - A
features/steps/generic_tests.py
    F 18:0 redirect_page - A
    F 4:0 get_page - A
    F 9:0 login_into_server - A
features/steps/classifications_chart.py
    F 4:0 click_estatisticas - A
    F 9:0 click_grafico_classificacoes - A
features/steps/classification.py
    F 46:0 check_classification - B
    F 11:0 classify - A
    F 30:0 click_on_save - A
    F 5:0 acess_patient - A
features/steps/register_user.py
    F 5:0 fill_fields - A
    F 39:0 click_button - A

```
* <p align = "justify"> A complexidade ciclomática revela que quase todas as classes e métodos do projeto estão satisfatórios, porém 3 métodos chegaram ao rank 'C', o que é inaceitável para os padrões definidos pelo plano de qualidade. E, portante, exigem refatoração.

#### 1.5.4. Densidade de Comentários

```python

apps/risk_rating/forms.py
    LOC: 197
    LLOC: 42
    SLOC: 146
    Comments: 1
    Single comments: 1
    Multi: 30
    Blank: 20
    - Comment Stats
        (C % L): 1%
        (C % S): 1%
        (C + M % L): 16%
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
apps/users/views.py
    LOC: 852
    LLOC: 384
    SLOC: 631
    Comments: 5
    Single comments: 8
    Multi: 73
    Blank: 140
    - Comment Stats
        (C % L): 1%
        (C % S): 1%
        (C + M % L): 9%

```


* <p align = "justify"> A densidade de comentários considerada ideal é de 10%, porém, ao longo do desenvolvimento, a equipe notou que nem sempre esta proporção é necessária. Logo, apesar de não termos atingido o índice ideal em 'views.py' e 'ml_classifier.py', este indicador não é considerado preocupante.

#### 1.5.5. Violações à Folha de Estilo

* <p align = "justify">Quando há uma violação, a build falha, o que obriga a equipe a não tolerar violações e sempre corrigir antes de aceitar pull requests.


## 2. Retrospectiva

### 2.1. Pontos Positivos

* Evolução em testes
* Cliente satisfeito com o produto
* Alta produtividade
* Melhoria de algumas métricas

### 2.2. Pontos Negativos

* Nem todas as métricas estão satisfatórias
* Ainda existem dívidas no projeto

### 2.3. A melhorar

* Dar mais atenção à qualidade do código
