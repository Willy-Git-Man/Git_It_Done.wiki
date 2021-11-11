`Tasks`
| id  | int |
| ------------- | ------------- |
| task_name  | varchar  |
| task_status  | boolean  |
| task_date| date |
| task_notes | text |
|listId | int |

`Lists`
| id  | int |
| ------------- | ------------- |
| list_name  | varchar  |
| userId  | int  |

`Users`
| id  | int |
| ------------- | ------------- |
| first_name  | varchar  |
| last_name  | varchar  |
| email | email |
| password | password |

`Subtasks`
| id  | int |
| ------------- | ------------- |
| sub_name  | varchar  |
| sub_status  | boolean  |
| sub_date| date |
| sub_notes | text |
|taskId | int |

