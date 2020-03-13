## Command : force
### Description
Even if it is not judged as a joke, the joke is forcibly evaluated and posted on twitter.

### Usage
```
/force DajareText
```

### Exsample Output
```
コマンド：/force
ダジャレ：布団が吹っ飛んだ
名前：xryuseix
```

## Command : katakana
### Description
Convert jokes to katakana. However, English cannot be converted.

### Usage
```
/katakana DajareText
```

### Exsample Output
```
コマンド：/katakana
ダジャレ：片仮名
読み：カタカナ
名前：xryuseix
```

## Command : katakana_hide
### Description
Convert jokes to katakana. However, English cannot be converted.
AND THE RESULT IS ONLY VISIBLE TO YOU.

### Usage
```
/katakana_hide DajareText
```

### Exsample Output
```
Katakana_hide : OK
コマンド：/katakana_hide
ダジャレ：片仮名
読み：カタカナ
```

## Command : talk
### Description
It is not a joke. Sentences are judged as conversational sentences.

### Usage
```
/talk DajareText
```

### Exsample Output
```

コマンド：/talk
テキスト：布団が吹っ飛んだ
名前：xryuseix
```
## Command : list
### Description
Show URL of this page.

### Usage
```
/list
```

### Exsample Output
```
https://github.com/rits-dajare/GASapps/wiki/Slack-Slash-Commands
```

## Command : info
### Description
Display the api-judgment result.

### Usage
```
/info DajareText
```

### Exsample Output
```
ダジャレ：布団が吹っ飛んだ
片仮名：フトンガフツトンダ
is_joke：true
evaluate：3.4990681162552164
include_sensitive：false
```

## Command : grade
### Description
Check your grades.
You cannot see other people's grades.
(If you set the command to "grade_with_tweet", you can tweet with it.)

### Usage
```
/grade
```

### Exsample Output
```
xryuseixさんのダジャレ成績
週間ダジャレ数：12
週間GPA：1.2
月間ダジャレ数：234
月間GPA：2.3
半期間ダジャレ数：3456
半期間GPA：4.5
```