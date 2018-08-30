### postsテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
title   | varchar | -          | false |“Audy S1"
contents   | text | -          | false |“Audy S1の異次元の走りを刮目せよ。”
tag   | array | -          | false |[“アウディ“, “A8”, “アウディ A8"]
image
flag

### usersテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
name   | varchar | -          | false |“Audy S1"
image   | text | -          | false |“Audy S1の異次元の走りを刮目せよ。”
url   | integer | -          | false |500000
flag



### user_postsテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
usser_id   | varchar | -          | false |“Audy S1"
post_id   | text | -          | false |“Audy S1の異次元の走りを刮目せよ。

### messagesテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
content   | varchar | -          | false | “https://www.youtube.com/watch?v=yrGxnfAV1R0”
title   | varchar | -          | false |“Audy S1"
description   | text | -          | false |“Audy S1の異次元の走りを刮目せよ。”
views   | integer | -          | false |500000
tag   | array | -          | false |[“アウディ“, “A8”, “アウディ A8"]
channel   | varchar | -          | false |“Audy公式チャンネル”
category | varchar | -          | false |“PV・CM”

### message_postsテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
url   | varchar | -          | false | “https://www.youtube.com/watch?v=yrGxnfAV1R0”
title   | varchar | -          | false |“Audy S1"
description   | text | -          | false |“Audy S1の異次元の走りを刮目せよ。”
views   | integer | -          | false |500000
tag   | array | -          | false |[“アウディ“, “A8”, “アウディ A8"]
channel   | varchar | -          | false |“Audy公式チャンネル”
category | varchar | -          | false |“PV・CM”

### message_usersテーブル

カラム名      | 型      | デフォルト | null  | 補足
--------------|---------|------------|-------|-----
id | integer | -   | false | 1
url   | varchar | -          | false | “https://www.youtube.com/watch?v=yrGxnfAV1R0”
title   | varchar | -          | false |“Audy S1"
description   | text | -          | false |“Audy S1の異次元の走りを刮目せよ。”
views   | integer | -          | false |500000
tag   | array | -          | false |[“アウディ“, “A8”, “アウディ A8"]
channel   | varchar | -          | false |“Audy公式チャンネル”
category | varchar | -          | false |“PV・CM”
