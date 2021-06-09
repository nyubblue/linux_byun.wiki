xargs - build and execute command lines from standard input

Ex:

date | xargs echo 'hello '

>> hello 2021 02 11 Mon

cat files_list.txt | xargs rm -r 