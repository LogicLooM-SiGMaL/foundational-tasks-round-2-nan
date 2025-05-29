# Please write your answers for Task 1B here ...

ashro@Aashu MINGW64 ~ (main)
$ mkdir mkdir foldername

ashro@Aashu MINGW64 ~ (main)
$ cd foldername

ashro@Aashu MINGW64 ~/foldername (main)
$ code .

ashro@Aashu MINGW64 ~/foldername (main)
$ git init
Initialized empty Git repository in C:/Users/ashro/foldername/.git/

ashro@Aashu MINGW64 ~/foldername (main)
$ git add .

ashro@Aashu MINGW64 ~/foldername (main)
$ git commit -m "Initial commit: Add index.html and readme.md"
[main (root-commit) 46b08f1] Initial commit: Add index.html and readme.md
 3 files changed, 13 insertions(+)
 create mode 100644 Image.png
 create mode 100644 index.html
 create mode 100644 readme.md

ashro@Aashu MINGW64 ~/foldername (main)
$ git branch -M main

ashro@Aashu MINGW64 ~/foldername (main)
$ git remote add origin
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from


ashro@Aashu MINGW64 ~/foldername (main)
$ git remote add origin https://github.com/Aashu2312/Aashu2312.github.io.git git push -u origin main
error: unknown switch `u'
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from


ashro@Aashu MINGW64 ~/foldername (main)
$ git remote add origin "https://github.com/Aashu2312/Aashu2312.github.io.git" git push -u origin main
error: unknown switch `u'
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from


ashro@Aashu MINGW64 ~/foldername (main)
$ git remote -v

ashro@Aashu MINGW64 ~/foldername (main)
$ git remote set-url origin https://github.com/Aashu2312/Aashu2312.github.io.git
error: No such remote 'origin'

ashro@Aashu MINGW64 ~/foldername (main)
$ git remote remove origin
git remote add origin https://github.com/Aashu2312/Aashu2312.github.io.git
error: No such remote: 'origin'

ashro@Aashu MINGW64 ~/foldername (main)
$ git remote remove origin

ashro@Aashu MINGW64 ~/foldername (main)
$ git remote add origin https://github.com/Aashu2312/Aashu2312.github.io.git

ashro@Aashu MINGW64 ~/foldername (main)
$ git branch -M main

ashro@Aashu MINGW64 ~/foldername (main)
$ git push -u origin main
To https://github.com/Aashu2312/Aashu2312.github.io.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/Aashu2312/Aashu2312.github.io.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

ashro@Aashu MINGW64 ~/foldername (main)
$ git pull origin main --allow-unrelated-histories
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 869 bytes | 144.00 KiB/s, done.
From https://github.com/Aashu2312/Aashu2312.github.io
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> origin/main
Merge made by the 'ort' strategy.
 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

ashro@Aashu MINGW64 ~/foldername (main)
$ git add .

ashro@Aashu MINGW64 ~/foldername (main)
$ git commit -m "Resolve merge conflicts"
[main 1c046fd] Resolve merge conflicts
 1 file changed, 1 insertion(+), 3 deletions(-)

ashro@Aashu MINGW64 ~/foldername (main)
$ git push -u origin main
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 12 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 675.38 KiB | 33.77 MiB/s, done.
Total 9 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/Aashu2312/Aashu2312.github.io.git
   641bc4b..1c046fd  main -> main
branch 'main' set up to track 'origin/main'.

ashro@Aashu MINGW64 ~/foldername (main)
$
