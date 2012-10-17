The server and worker processes running on Heroku expect certain environment variables to be set.
The processes are started with the commands

    web: target/start ${JAVA_OPTS} -Dconfig.resource=production.conf -Dhttp.port=${PORT} -DapplyEvolutions.default=true -Ddb.default.url=${DATABASE_URL} -Ddb.default.driver=org.postgresql.Driver -Dsmtp.mock=false -Dlogger.resource=productionlog.xml
    worker: java -cp "target/staged/*" ${JAVA_OPTS} -Ddatasource.default.url=${DATABASE_URL} -Ddatasource.default.driver=org.postgresql.Driver -Dlogback.configurationFile=workerprodlog.xml JobHandler 

Additional environment values are referenced in different configuration files. The list of variables used is:

    APPLICATION_SECRET   # unique key used for encrypting session cookies. [application.conf]     
    DATABASE_URL         # pointer to datbase in the form postgres://username:password@host:port/database. [cmd line]           
    JAVA_OPTS            # vm options. Set to: -Xmx384m -Xss512k -XX:+UseCompressedOops. [cmd line]
    LOG_EMAIL            # email address receiving errors logged by the server and worker. [productionlog.xml, workerprodlog.xml]        
    LOG_SUBJECT_PREFIX   # Subject line prefix used for email messages with error logs. [productionlog.xml, workerprodlog.xml]          
    SENDGRID_PASSWORD    # Password used for SendGrid email plugin. [application.conf, productionlog.xml, workerprodlog.xml]          
    SENDGRID_USERNAME    # Username used for SendGrid email plugin. [application.conf, productionlog.xml, workerprodlog.xml]          
    SERVER_NAME          # Identifier for server. Log emails are sent from ${SERVER_NAME}-server@overviewproject.org. [productionlog.xml, workerprodlog.xml]                 

The values of the environment variables set on Heroku can be listed using the command

    heroku config --app overview

