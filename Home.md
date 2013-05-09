Red Deer project is extensible framework supporting building automated Eclipse tests. Red Deer provides high level API for comfortable testing of standard Eclipse components and also allows creating and extending own product API to be used in your specific tests either build on RedDeer abstract classes or just only API provided for SWT. For more information see [[User Guide | User-Guide ]] or [[Frequently asked questions | frequently-asked-questions]]

In you Eclipse based IDE you can install RedDeer from one of these p2 update sites:
For for last stable version (0.3.1) - for [[Kepler | http://www.eclipse.org/kepler/ ]]
```
http://download.jboss.org/jbosstools/updates/stable/kepler/core/reddeer/0.3.1/
```
For for last stable version (0.2.0) - for [[Juno | http://www.eclipse.org/juno/ ]]
```
http://download.jboss.org/jbosstools/updates/stable/juno/core/reddeer/0.2.0/
```
For last nightly development version built from master (0.4.0-SNAPSHOT) - for [[Kepler | http://www.eclipse.org/kepler ]]
```
http://download.jboss.org/jbosstools/builds/staging/RedDeer_master/all/repo/
```

There is a basic simplified RedDeer structure:
[[img/reddeer-schema.png]]


Note that RedDeer is still in incubation phase until version 1.0 so API can change between each version. 