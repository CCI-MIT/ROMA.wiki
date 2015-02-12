This page will deal with the implementation of Vensim (the technology behind EnROADS). For a comprehensive documentation and notes about this model please visit [EnROADS Model](http://climatecolab.org/resources/-/wiki/Main/EnROADS+by+Climate+Interactive).
***
The Pangaea Model is based on the modelling sofware from Vensim. In 2014 Contests of the Climate CoLab EnROADS Models were based on Vensim simulations.

Pangaea uses Java Native Interface (JNI) to run Vensim-based models which makes setup and implementation a little bit different from the rest of the models.

For further documentation please visit [http://vensim.com/](http://vensim.com/).
***
# Setup Pangaea [Linux Only]
1.) Obtain the latest tar file from the Climate CoLab. If you are an external entity, you might purchase Vensim DLL (part of Vensim DSS) from [http://www.vensim.com](http://www.vensim.com). The folder structure as obtained from the CoLab should look like this:
```
pangaea_vensim
   /apache-tomcat-6.0.26
   /jdk1.6.0_21
   /vensim_dll
   /vensim_model
```

2.) Edit paths in `pangaea_vensim/apache-tomcat-6.0.26/webapps/pangaea-servlet/WEB-INF/classes/pangaea.properties` to reflect your local system configuration.
Note that you should configure CoLab models (via the model paths) that should be run via Pangaea.

3.) Additionally, create `pangaea_vensim/apache-tomcat-6.0.26/bin/setenv.sh` and add `JAVA_HOME` as well as `JRE_HOME`.

4.) Set an appropriate port in `pangaea_vensim/apache-tomcat-6.0.26/conf/server.xml` and start your tomcat instance.

5.) At this time you should be able to access [http://localhost:PANGAEA_PORT/pangaea-servlet/rest/run/enroads](http://localhost:PANGAEA_PORT/pangaea-servlet/rest/run/enroads) with an output similar to:

```
Temperature increase 
2C=0.59340245;0.658988;0.69617677;0.7076764; ...
```

6.) If you are running a local CoLab instance you might edit the latest simulation record for EnROADS in your database to reflect the local model instance URL (`default_simulation` table).

# Start/stop Pangaea vensim

Pangaea is based on Apache Tomcat. To start the software simply execute
'''
sh pangaea_vensim/apache-tomcat-6.0.26/bin/startup.sh
'''
or 
'''
sh pangaea_vensim/apache-tomcat-6.0.26/bin/shutdown.sh
'''