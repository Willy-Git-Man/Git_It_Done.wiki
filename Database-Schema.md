`Tasks`
| id  | int |
| ------------- | ------------- |
| task_name  | varchar  |
| task_status  | boolean  |
| task_date| date |
| task_notes | text |
|listId | int |

`listId` references `Lists` table


----------------------------------

`Lists`
| id  | int |
| ------------- | ------------- |
| list_name  | varchar  |
| userId  | int  |

`userId` references `Users` table 


----------------------------------

`Users`
| id  | int |
| ------------- | ------------- |
| first_name  | varchar  |
| last_name  | varchar  |
| email | email |
| hashedPassword | hashedPassword |

----------------------------------

`Subtasks`
| id  | int |
| ------------- | ------------- |
| sub_name  | varchar  |
| sub_status  | boolean  |
| sub_date| date |
| sub_notes | text |
|taskId | int |

`taskId` references `Tasks` table 

