# How to a list or other data to a file or a text file: 

### 1. save to a text file. 
\# open a file for writing:
> fp = open('local.txt','w')

\# don't forget to close the file    
fp.close()  

\# or better
> with open('local.txt','w') as fp:  
>     fp.write("\n".join(itemlist))

### 2. save to pickle    
> import pickle  

\# 
> with open('outfile', 'wb') as fp:  
>     pickle.dump(itemlist, fp)  

\# to load back  
> with open ('outfile.pkl', 'rb') as fp:  
>     itemlist = pickle.load(fp)

### 3. simplejson : also works well for nested lists :)  
>>> import simplejson  
>>> with open('output.txt','w') as fp:  
>>>     simplejson.dump([1,2,3,4],fp)  

\# To load back:  
> simplejson.load(f) to read back what's been written. 

[Ref](https://stackoverflow.com/questions/899103/writing-a-list-to-a-file-with-python)