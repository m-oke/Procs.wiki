# URLについて
URLの割り当て(ルーティング)は`Procs/config/route.rb`で指定している．


|                        Prefix | Verb   | URI Pattern                                                                       | Controller#Action             |          Purpose      |
| ----------------------------- | ------ | --------------------------------------------------------------------------------- | ----------------------------- |--------------------------------------|
|                          root | GET    | /                                                                                 | lessons#index                 | |
|       answers_lesson_question | GET    | /lessons/:lesson_id/questions/:question_id/answers(.:format)                      | answers#index                 | |
|              lesson_questions | GET    | /lessons/:lesson_id/questions(.:format)                                           | questions#index               | |
|                               | POST   | /lessons/:lesson_id/questions(.:format)                                           | questions#create              | |
|           new_lesson_question | GET    | /lessons/:lesson_id/questions/new(.:format)                                       | questions#new                 | |
|          edit_lesson_question | GET    | /lessons/:lesson_id/questions/:question_id/edit(.:format)                         | questions#edit                | |
|               lesson_question | GET    | /lessons/:lesson_id/questions/:question_id(.:format)                              | questions#show                | |
|                               | PATCH  | /lessons/:lesson_id/questions/:question_id(.:format)                              | questions#update              | |
|                               | PUT    | /lessons/:lesson_id/questions/:question_id(.:format)                              | questions#update              | |
|                               | DELETE | /lessons/:lesson_id/questions/:question_id(.:format)                              | questions#destroy             | |
|        lesson_student_answers | GET    | /lessons/:lesson_id/questions/:question_id/students/:student_id/answers(.:format) | answers#index                 | |
|                  join_lessons | GET    | /lessons/join(.:format)                                                           | user_lessons#new              | |
|                               | POST   | /lessons/join(.:format)                                                           | user_lessons#create           | |
|              students_lessons | GET    | /lessons/:lesson_id/students(.:format)                                            | lessons#students              | |
|               student_lessons | GET    | /lessons/:lesson_id/students/:student_id(.:format)                                | lessons#student               | |
|                       lessons | GET    | /lessons(.:format)                                                                | lessons#index                 | |
|                               | POST   | /lessons(.:format)                                                                | lessons#create                | |
|                    new_lesson | GET    | /lessons/new(.:format)                                                            | lessons#new                   | |
|                   edit_lesson | GET    | /lessons/:id/edit(.:format)                                                       | lessons#edit                  | |
|                        lesson | GET    | /lessons/:id(.:format)                                                            | lessons#show                  | |
|                               | PATCH  | /lessons/:id(.:format)                                                            | lessons#update                | |
|                               | PUT    | /lessons/:id(.:format)                                                            | lessons#update                | |
|                               | DELETE | /lessons/:id(.:format)                                                            | lessons#destroy               | |
|        answers_select_version | GET    | /ajax/answers/select_version(.:format)                                            | answers#select_version        | |
|         lessons_tab_back_home | GET    | /ajax/lessons/tab_back_home(.:format)                                             | lessons#tab_back_home         | |
|           answers_diff_select | POST   | /ajax/answers/diff_select(.:format)                                               | answers#diff_select           | |
|        lessons_internet_check | POST   | /ajax/lessons/internet_check(.:format)                                            | lessons#internet_check        | |
|  questions_get_exist_question | POST   | /ajax/questions/get_exist_question(.:format)                                      | questions#get_exist_question  | |
|                     questions | GET    | /public_questions(.:format)                                                       | questions#public_questions    | |
|              answers_question | GET    | /questions/:question_id/answers(.:format)                                         | answers#index                 | |
|                      question | GET    | /questions/:question_id(.:format)                                                 | questions#show                | |
|                       answers | POST   | /answers(.:format)                                                                | answers#create                | |
|              new_user_session | GET    | /users/sign_in(.:format)                                                          | users/sessions#new            | |
|                  user_session | POST   | /users/sign_in(.:format)                                                          | users/sessions#create         | |
|          destroy_user_session | DELETE | /users/sign_out(.:format)                                                         | users/sessions#destroy        | |
|                 user_password | POST   | /users/password(.:format)                                                         | users/passwords#create        | |
|             new_user_password | GET    | /users/password/new(.:format)                                                     | users/passwords#new           | |
|            edit_user_password | GET    | /users/password/edit(.:format)                                                    | users/passwords#edit          | |
|                               | PATCH  | /users/password(.:format)                                                         | users/passwords#update        | |
|                               | PUT    | /users/password(.:format)                                                         | users/passwords#update        | |
|      cancel_user_registration | GET    | /users/cancel(.:format)                                                           | users/registrations#cancel    | |
|             user_registration | POST   | /users(.:format)                                                                  | users/registrations#create    | |
|         new_user_registration | GET    | /users/sign_up(.:format)                                                          | users/registrations#new       | |
|        edit_user_registration | GET    | /users/edit(.:format)                                                             | users/registrations#edit      | |
|                               | PATCH  | /users(.:format)                                                                  | users/registrations#update    | |
|                               | PUT    | /users(.:format)                                                                  | users/registrations#update    | |
|                               | DELETE | /users(.:format)                                                                  | users/registrations#destroy   | |
|                          help | GET    | /help(.:format)                                                                   | help#index                    | |
|                    help_index | GET    | /help/index(.:format)                                                             | help#index                    | |
|              help_user_create | GET    | /help/user_create(.:format)                                                       | help#user_create              | |
|    help_student_attend_lesson | GET    | /help/student_attend_lesson(.:format)                                             | help#student_attend_lesson    | |
|    help_student_view_question | GET    | /help/student_view_question(.:format)                                             | help#student_view_question    | |
|           help_student_answer | GET    | /help/student_answer(.:format)                                                    | help#student_answer           | |
|           help_student_result | GET    | /help/student_result(.:format)                                                    | help#student_result           | |
|    help_teacher_lesson_create | GET    | /help/teacher_lesson_create(.:format)                                             | help#teacher_lesson_create    | |
|  help_teacher_question_create | GET    | /help/teacher_question_create(.:format)                                           | help#teacher_question_create  | |
|      help_teacher_view_answer | GET    | /help/teacher_view_answer(.:format)                                               | help#teacher_view_answer      | |
|      help_teacher_view_result | GET    | /help/teacher_view_result(.:format)                                               | help#teacher_view_result      | |
|   help_teacher_web_plagiarism | GET    | /help/teacher_web_plagiarism(.:format)                                            | help#teacher_web_plagiarism   | |
| help_teacher_local_plagiarism | GET    | /help/teacher_local_plagiarism(.:format)                                          | help#teacher_local_plagiarism | |
|         help_admin_admin_page | GET    | /help/admin_admin_page(.:format)                                                  | help#admin_admin_page         | |
|         help_admin_user_roles | GET    | /help/admin_user_roles(.:format)                                                  | help#admin_user_roles         | |
|                   sidekiq_web |        | /sidekiq                                                                          | Sidekiq::Web                  | |
|                   rails_admin |        | /admin                                                                            | RailsAdmin::Engine            | |

Routes for RailsAdmin::Engine:
|   dashboard | GET        | /                                  | rails_admin/main#dashboard   | |
|       index | GET|POST   | /:model_name(.:format)             | rails_admin/main#index       | |
|         new | GET|POST   | /:model_name/new(.:format)         | rails_admin/main#new         | |
|      export | GET|POST   | /:model_name/export(.:format)      | rails_admin/main#export      | |
| bulk_action | POST       | /:model_name/bulk_action(.:format) | rails_admin/main#bulk_action | |
|        show | GET        | /:model_name/:id(.:format)         | rails_admin/main#show        | |
|        edit | GET|PUT    | /:model_name/:id/edit(.:format)    | rails_admin/main#edit        | |
|      delete | GET|DELETE | /:model_name/:id/delete(.:format)  | rails_admin/main#delete      | |
