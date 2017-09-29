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


# pandas data frame reshaping   

### 1. From long to wide  
> df.pivot(index='date', columns='name', values='dollars')  
- Whatever column you specify as the columns argument will be used to create new columns (each unique entry will form a new column).    
- The column you specify as the values argument will form the values of those columns, and the index will be made up of… you guessed it, the column you specify as the index argument.  
- The format of this table can be referred to as:
- - wide format, because the table is now wider rather than longer.
-- unstacked format, because the individual observations (one person/one date) are no longer stacked on top of each other.

- A bit confusingly, pandas dataframes also come with a pivot_table method, which is a generalization of the pivot method. Whenever you have duplicate values for one index/column pair, you need to use the pivot_table. Let’s look at one example. 

### 2. plus aggregation  
> In  : df_cookies.pivot_table(index='date', columns='name',  values='cookies_sold', aggfunc='sum')  
> Out :  
> name        George  Lisa  Michael  
> date  
> 2000-01-01  3       7     3  

### 3. Transposing data  
> df.T

### 4. melt: from wide to long   

### 5. Stacking and unstacking data  
for data frame which has multiple index.  
>  df_multi = df.set_index(['date', 'name'])   
>  df_multi.unstack()  


pd.melt(df, id_vars='country', value_vars=[2010, 2011, 2012])  
 [ref](https://hackernoon.com/reshaping-data-in-python-fa27dda2ff77)  



# Tidy Data in Python




[ref](http://www.jeannicholashould.com/tidy-data-in-python.html)

