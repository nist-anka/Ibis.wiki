Class ibisAPI provides functionality that allows programmers to write plugins to ibis application.

## Loading data
    There are currently 3 functions  and one class defined.
1. Class **OpenFileParam**

   This class defines parameters describing properties of the file to be opened.

*         QString fileName - name of the file to open.
*         QString objectName - name that will be displayed on the list of objects.
*         bool isReference - set true for one main object.
*         bool isLabel -  load image as label image.
*         SceneObject * loadedObject - object returned by the object reader.
*         SceneObject * secondaryObject - there may be a secondary object read in as in the case of some *.tag files. 
*         SceneObject * parent - the loaded object will be attached to parent or to the World object if parent is null.

1. Function **OpenFiles( OpenFileParams * params, bool addToScene = true )** 

1.     

