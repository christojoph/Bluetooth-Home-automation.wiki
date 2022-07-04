char a;
void setup()
{
Serial.begin(9600);
pinMode(10,OUTPUT);
pinMode(9,OUTPUT);
pinMode(8,OUTPUT);
pinMode(7,OUTPUT);
digitalWrite(10,HIGH);
digitalWrite(9,HIGH);
digitalWrite(8,HIGH);
digitalWrite(7,HIGH);
}

void loop()
{
 if(Serial.available()>0)
 {
  a=Serial.read();
 }
 if(a=='a')
 {
  digitalWrite(10,LOW);
  
 }
  if(a=='b')
 {
  digitalWrite(10,HIGH);
  
 }
  if(a=='c')
 {
  digitalWrite(9,LOW);
  
 }
  if(a=='d')
 {
  digitalWrite(9,HIGH);
  
 }
  if(a=='e')
 {
  digitalWrite(8,LOW);
  
 }
  if(a=='f')
 {
  digitalWrite(8,HIGH);
  
 }
  if(a=='g')
 {
  digitalWrite(7,LOW);
  
 }
  if(a=='h')
 {
  digitalWrite(7,HIGH);
  
 }
}
