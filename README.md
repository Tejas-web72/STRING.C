#include <stdio.h>
#include <string.h>
int atsign(const char email[50]){
//check does it has one @
int count=0;
int i=0;
while(email[i]!='\0'){
if(email[i]=='@'){
count++;
}
i++;
}
return count;
}
int findlength(char password[]){
//Check does it has length from 8 to 12 words
int i=0;
while(password[i]!='\0'){
i++;}
return i;
}
//for email length
int lengthemail(char email[]){
int j=0;
while(email[j]!='\0'){
j++;}
return j;
}
//check email
//check password
int main() {
char email[100];
char password[100];
char emailE[100];
char passwordE[100];
int l=0;
int p=0;
re_enter:
printf("enter email\n");
scanf("%s",email);
int count=atsign(email);
if(count!=1){
printf("the email is not valid\n");
goto re_enter;
}
else{
printf("email is valid\n");
}
printf("%d",count);
re_enterp:
printf("enter the password\n");
scanf("%s",password);
int length=findlength(password);
if(length<8||length>12){
printf("the length of the password must be 8 to 12\n");
printf("%d",length);
goto re_enterp;
}
printf("%d",length);
//login
re_enterE:
printf("enter email to login\n");
scanf("%s",emailE);
int lengthe=lengthemail(emailE);
for(int i=0;i<lengthe;i++){
if(email[i]==emailE[i]){
l++;
}
}
if(l==lengthe){
printf("email entered is correct\n");
}
else{
printf("the email is incorrect\n");
goto re_enterE;
}
re_pass:
printf("enter the password to login\n");
scanf("%s",passwordE);
for(int i=0;i<length;i++){
if(password[i]==passwordE[i]){
p++;
}
}
if(p==length){
printf("password entered is correct\n");
}
else{
printf("the password is incorrect\n");
goto re_pass;
}
return 0;
}
