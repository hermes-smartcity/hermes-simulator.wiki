Para la configuración del envío de e-mails con los resultados de las simulaciones, se debe crear un archivo de propiedades con los parámetros de conexión. El archivo debe llamarse '`Email.properties`'y debe ubicarse en el directorio '`src\main\resources\`'. El fichero contendrá las siguientes líneas, con los valores de configuración de tu correo:

`mail.smtp.port=`  
`mail.smtp.auth=`  
`mail.smtp.starttls.enable=`  
`mail.smtp.host=`  
`mail.smtp.user=`  
`mail.smtp.password=`  

Por ejemplo, para Gmail:

`mail.smtp.port=587`  
`mail.smtp.auth=true`  
`mail.smtp.starttls.enable=true`  
`mail.smtp.host=smtp.gmail.com`  
`mail.smtp.user=mi_correo@gmail.com`  
`mail.smtp.password=mi_clave`  

