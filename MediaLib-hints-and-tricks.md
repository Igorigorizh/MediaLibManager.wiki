## Application test inside the container
1. get id of currently running container-> $ docker ps -a

CONTAINER ID   IMAGE                      COMMAND                  CREATED          STATUS         
50a862e85f1f   medialibmanager_medialib   "python ./medialib/_…"   17 minutes ago   Up 17 minutes  
e2d16e10df93   medialibmanager_webui      "apachectl -DFOREGRO…"   17 minutes ago   Up 17 minutes  

2. $ docker exec -it 50a862e85f1f   bash
3. run python -> $python
4. import medialib.myMediaLib_tools

Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/medialib/MediaLibManager/medialib/myMediaLib_tools.py", line 22, in <module>
    from myMediaLib_init import readConfigData
ModuleNotFoundError: No module named 'myMediaLib_init'

---> working in bash environment but not with python since nested modules are not seen

Solution: 

import sys

sys.path.insert(0, "./medialib")

import medialib.myMediaLib_tools --> OK
### sys.path permanent issue fix
1. add './medialib' to the container at container building phase
2. Dockerfile update with ENV
************
ENV PYTHONPATH="$PYTHONPATH:./medialib"
************

