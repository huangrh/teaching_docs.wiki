# How to a list or other data to a file or a text file: 

### 1. save to a text file. 
\# open a file for writing:
> filename = open('local.txt','w')

\# or better
> with open('local.txt','w') as fp:  
>     fp.write("\n".join(itemlist))


