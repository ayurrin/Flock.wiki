### postsテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
title   | text | -          | false |
contents   | text | -          | false |
image | string |
flag

### usersテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
name   | string | -          | false |
image   | string | -          | false |
url   | string | -          | false |
flag



### user_postsテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
user_id   | integer | -          | false |
post_id   | integer | -          | false |

### messagesテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
content   | text | -          | false | 
sender_id   | integer | -          | false |
reciever_id    | integer | -          | false |
