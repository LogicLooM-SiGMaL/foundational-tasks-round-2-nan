
ashro@Aashu MINGW64 ~ (main)
$ whoami
ashro

ashro@Aashu MINGW64 ~ (main)
$ pwd
/c/Users/ashro

ashro@Aashu MINGW64 ~ (main)
$ mkdir task1

ashro@Aashu MINGW64 ~ (main)
$ cd task1

ashro@Aashu MINGW64 ~/task1 (main)
$ wget <https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/edit> -O myfirsttask.xlsx
bash: https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/edit: No such file or directory

ashro@Aashu MINGW64 ~/task1 (main)
$ wget <https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/edit> -O myfirsttask.xlsx
bash: https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/edit: No such file or directory

ashro@Aashu MINGW64 ~/task1 (main)
$ wget "https://docs.google.com/spreadsheets/d/1j567n5TZV6WLcTHyPWreRLQ-kSRojIzh/export?format=xlsx" -O myfirsttask.xlsx
--2025-05-29 16:39:50--  https://docs.google.com/spreadsheets/d/1j567n5TZV6WLcTHyPWreRLQ-kSRojIzh/export?format=xlsx
Resolving docs.google.com (docs.google.com)... 172.217.167.206
Connecting to docs.google.com (docs.google.com)|172.217.167.206|:443... connected.
HTTP request sent, awaiting response... 404 Not Found
2025-05-29 16:39:51 ERROR 404: Not Found.


ashro@Aashu MINGW64 ~/task1 (main)
$ wget <https://docs.google.com/spreadsheets/u/0/d/1SnD-43TWlYfrxzpXl2IpzP7NOj9pdeev/edit?usp=sheets_home&ths=true&rtpof=true> -O myfirsttask.xlsx
[1] 708
bash: https://docs.google.com/spreadsheets/u/0/d/1SnD-43TWlYfrxzpXl2IpzP7NOj9pdeev/edit?usp=sheets_home: No such file or directory
[2] 709
bash: myfirsttask.xlsx: command not found
[1]   Exit 1                  wget < https://docs.google.com/spreadsheets/u/0/d/1SnD-43TWlYfrxzpXl2IpzP7NOj9pdeev/edit?usp=sheets_home
[2]+  Done                    ths=true

ashro@Aashu MINGW64 ~/task1 (main)
$ wget "https://docs.google.com/spreadsheets/u/0/d/1SnD-43TWlYfrxzpXl2IpzP7NOj9pdeev/edit?usp=sheets_home&ths=true&rtpof=true" -O myfirsttask.xlsx
--2025-05-29 16:42:08--  https://docs.google.com/spreadsheets/u/0/d/1SnD-43TWlYfrxzpXl2IpzP7NOj9pdeev/edit?usp=sheets_home&ths=true&rtpof=true
Resolving docs.google.com (docs.google.com)... 172.217.167.206
Connecting to docs.google.com (docs.google.com)|172.217.167.206|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [text/html]
Saving to: 'myfirsttask.xlsx'

myfirsttask.xlsx        [ <=>                ]  16.85K  --.-KB/s    in 0.05s

2025-05-29 16:42:09 (357 KB/s) - 'myfirsttask.xlsx' saved [17257]


ashro@Aashu MINGW64 ~/task1 (main)
$ xlsx2csv -s 1 myfirsttask.xlsx scores1.csv

ashro@Aashu MINGW64 ~/task1 (main)
$

ashro@Aashu MINGW64 ~/task1 (main)
$
cut -d, -f1,3 scores1.csv > cleaned.csv

ashro@Aashu MINGW64 ~/task1 (main)
$ grep -c "Tamil Nadu" cleaned.csv
0

ashro@Aashu MINGW64 ~/task1 (main)
$
