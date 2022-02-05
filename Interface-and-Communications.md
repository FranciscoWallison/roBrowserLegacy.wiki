# [From Rathena Doc](https://github.com/rathena/rathena/blob/master/doc/source_doc.txt)

## We have 3 types of communication:

 ### 1. serv <=> serv  (AH,HA,HZ,ZH)
------------------------------------
     This type of server-to-server communication is referred to as "inter-serv" communication.

  ### 2. serv <=> client  (AC,CA,HC,CH,ZC,CZ)
------------------------------------
     This is what our servs send or receive to a player client.

  ### 3. serv <=> console/terminal
------------------------------------
     This is the only kind of communication which doesn't use packets (currently).
     It's only done in localhost from console to servs (a way to input args in servs runtime).