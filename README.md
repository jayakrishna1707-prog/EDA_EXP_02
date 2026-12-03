**Netflix Shows & Movies**

**Aim**

To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

**Procedure / Algorithm**

Step 1: Load and Explore the Dataset

Step 2: Analyze Missing Values

Step 3: Perform Data Indexing and Selection

Step 4: Create New Columns

Step 5: Perform Vectorized String Operations

Step 6: Perform Aggregation and Grouping

Step 7: Perform Frequency Analysis

Step 8: Create Pivot Tables

Step 9: Perform Hierarchical Indexing (MultiIndex)

Step 10: Combine DataFrames

Step 11: Analyze Netflix Additions Over Time

Step 12: Generate Summary Report

**Program**
```
Name: Amruthavarshini Gopal
Register Number: 212223230013
import pandas as pd
##1) Load and Explore the Dataset
df=pd.read_csv("https://raw.githubusercontent.com/allenkong221/netflix-titles-dataset/main/netflix_titles.csv")
df
df.head()
df.tail()
print(df.shape)
print("Rows :",df.shape[0])
print("Columns :",df.shape[1])
for col in df.columns:
    print(col)
print(df.columns)
print(df.dtypes)
df.info()
df.describe()

##2) Analyze Missing Values
## a) Identify missing values in each column
df.isnull()
df.isnull().sum()
## b) Calculate missing-value percentage
(df.isnull().sum()/len(df))*100
print(df['director'].isnull().sum()/len(df['director'])*100)
## c) Replace missing values in director
df['director']=df['director'].fillna('Unknown')
print(df['director'].isnull().sum()/len(df['director'])*100)
## d) Replace missing values in country
df['country']=df['country'].fillna('Unknown')
## e) Replace missing values in cast
df['cast']=df['cast'].fillna('Unknown')
## f) Replace missing values in rating
df['rating']=df['rating'].fillna('Unknown')
## g) Check missing values after filling
df.isnull().sum()
## h) Create another DataFrame by removing rows with missing director and country
df_drop=df.dropna(subset=['director','country'])
## i) Display the new DataFrame
df_drop.head()

## 3) Perform Data Indexing and Selection
##a) Display only Movie records
movies=df.loc[df['type']=='Movie']
print(movies.head())
## b) Display only TV Show records
tv_show=df.loc[df['type']=='TV Show']
print(tv_show)
## c) Display only title, country, and release_year
print(df[['title','country','release_year']])
##d) Display rows from index 100 to 120
print(df.loc[100:120])
## e) Display Movies released after 2018
print(df.loc[(df['type']=='Movie') & (df['release_year']>2018)])
## f) Display titles produced in India
df.loc[df['country'].str.contains('India',na=False),['title','country']]
## g) Display TV Shows from the United States
df.loc[(df['type']=='TV Show') & (df['country'].str.contains("United States",na=False))]
## h) Display Movies with rating PG-13
df.loc[(df['type']=='Movie') & (df['rating']=='PG-13')]

##4) Create New Columns
## a) Create Title Length
df['Title Length']=df['title'].str.len()
print(df['Title Length'].head())
## b) Create Movie Age
df['Movie Age']=2026-df['release_year']
print(df['Movie Age'])
## c) Create Is Recent Content
df['Is Recent Content']=df['release_year']>2018
print(df['Is Recent Content'])
## d) Display the new columns
print(df[['title','release_year','Title Length','Movie Age','Is Recent Content']].head())
## e) Longest title
longest_index=df['Title Length'].idxmax()
print(df.loc[longest_index,'title'])
## f) Shortest title
shortest_index=df['Title Length'].idxmin()
print(df.loc[shortest_index,'title'])
## g) Average Movie Age
print(df['Movie Age'].mean())
##h) Oldest content
oldest_index=df['release_year'].idxmin()
print(df.loc[oldest_index,['title','release_year']])
##i) Newest content
newest_index=df['release_year'].idxmax()
print(df.loc[newest_index,['title','release_year']])

##5) Perform Vectorized String Operations
##a) Titles in uppercase
print(df['title'].str.upper())
## b) Titles in lowercase
print(df['title'].str.lower())
## c) Length of each title
print(df['title'].str.len())
## d) Titles containing Love
df.loc[df['title'].str.contains('Love',na=False,case=False),['title']]
## e) Titles containing Life
df.loc[df['title'].str.contains('Life',na=False,case='False'),['title']]
## f) Titles starting with The
df.loc[df['title'].str.startswith('The',na='False'),['title']]
## g) Titles ending with Story
df.loc[df['title'].str.endswith('Story',na='False'),['title']]
## h) Extract first genre from listed_in
df['Primary Genre']=df['listed_in'].str.split(',').str[0]
print(df['Primary Genre'].head())
## i) Display Primary Genre
df[['title', 'listed_in', 'Primary Genre']].head()

## 6) Perform Aggregation and Grouping
## a) Number of Movies and TV Shows
df.groupby('type')['title'].count()
## b) Average release year by content type
df.groupby('type')['release_year'].mean()
## c) Number of titles in each rating category
df.groupby('rating')['title'].count()

## 7) Perform Frequency Analysis
## a) Top 10 countries with highest number of Netflix titles
countries=df['country'].dropna().str.split(',').explode().str.strip()
countries.value_counts().head(10)
## b) Top 10 directors by number of titles
directors=df['director'].dropna().str.split(',').explode().str.strip()
directors.value_counts().head(10)
## c) Top 10 most common genres
genres=df['listed_in'].dropna().str.split(',').explode().str.strip()
genres.value_counts().head(10)

## 8) Create Pivot Tables
##a) Distribution of Movies and TV Shows across countries
country_data = df.assign(
    country=df['country'].str.split(',')
).explode('country')

country_data['country'] = country_data['country'].str.strip()

pivot_country = country_data.pivot_table(
    index='country',
    columns='type',
    values='title',
    aggfunc='count',
    fill_value=0
)
print(pivot_country)

## b) Distribution of Movies and TV Shows by release year
pivot_year = df.pivot_table(
    index='release_year',
    columns='type',
    values='title',
    aggfunc='count',
    fill_value=0
)
print(pivot_year)

## 9) Perform Hierarchical Indexing (MultiIndex)
## a) Create MultiIndex using country and type
multi_df = df.set_index(['country', 'type'])
## b) Display Movies from India
multi_df.loc['India', 'Movie']
## c) Display TV Shows from United States
multi_df.loc['United States', 'TV Show']

## 10) Combine DataFrames
## a) Split dataset into Movies and TV Shows
movies = df[df['type'] == 'Movie']
tv_shows = df[df['type'] == 'TV Show']
## b) Concatenate Movies and TV Shows
combined_df = pd.concat([movies, tv_shows])
print(combined_df.head())
## c) Create Title & Director DataFrame
title_director = df[['title', 'director']]
## d) Create Title & Country DataFrame
title_country = df[['title', 'country']]
## e) Merge using title
merged_df = pd.merge(
    title_director,
    title_country,
    on='title'
)
print(merged_df.head())

## 11) Analyze Netflix Additions Over Time
## a) Convert date_added
df['date_added'] = pd.to_datetime(df['date_added'], errors='coerce')
## b) Extract Year Added
df['Year Added'] = df['date_added'].dt.year
## c) Extract Month Added
df['Month Added'] = df['date_added'].dt.month_name()
## d) Display the new columns
print(df[['title', 'date_added', 'Year Added', 'Month Added']].head())
## e) Number of Movies and TV Shows added each year
yearly_additions = df.groupby(
    ['Year Added', 'type']
).size().unstack(fill_value=0)

print(yearly_additions)
## f) Number of Movies and TV Shows added each month
monthly_additions = df.groupby(
    ['Month Added', 'type']
).size().unstack(fill_value=0)
print(monthly_additions)

## 12) Generate a Summary Report
## a) Which country has the highest Netflix content?
countries = df['country'].dropna().str.split(',').explode().str.strip()
top_country = countries.value_counts().idxmax()
print("Country with highest Netflix content:", top_country)
print(countries.value_counts().head(10))

## b) Which year has the highest number of additions?
year_counts = df['Year Added'].value_counts()
highest_year = year_counts.idxmax()
highest_count = year_counts.max()
print("Year with highest additions:", highest_year)
print("Number of additions:", highest_count)
## c) What is the most common rating?
most_common_rating = df['rating'].value_counts().idxmax()
print("Most common rating:", most_common_rating)
## d) What is the most common genre?
genres = df['listed_in'].dropna().str.split(',').explode().str.strip()
most_common_genre = genres.value_counts().idxmax()
print("Most common genre:", most_common_genre)
## e) Percentage of Movies and TV Shows
type_counts = df['type'].value_counts()
type_percentage = (type_counts / len(df)) * 100
print(type_percentage)

## Meaningful observations
print("Country with highest content:", countries.value_counts().idxmax())
print("Year with highest additions:", df['Year Added'].value_counts().idxmax())
print("Most common rating:", df['rating'].value_counts().idxmax())
print("Most common genre:", genres.value_counts().idxmax())
print("Content percentage:")
print((df['type'].value_counts() / len(df)) * 100)
```

**Ouptut**

<img width="1366" height="472" alt="Screenshot 2026-09-15 180315" src="https://github.com/user-attachments/assets/2f8653cc-52cf-44d3-97f3-5f6d74fc076e" />

<img width="1366" height="476" alt="Screenshot 2026-09-15 180328" src="https://github.com/user-attachments/assets/adcd4736-f220-4124-b541-8ccee0514bff" />

<img width="212" height="97" alt="Screenshot 2026-09-15 180335" src="https://github.com/user-attachments/assets/9c8ca5be-f608-4f87-8f93-5083adda8ebb" />

<img width="230" height="313" alt="Screenshot 2026-09-15 180341" src="https://github.com/user-attachments/assets/a408435e-98e4-4444-827c-2a606957a4df" />


<img width="930" height="102" alt="Screenshot 2026-09-15 180349" src="https://github.com/user-attachments/assets/f9db3a38-19ea-4d4a-9f5b-89bf0b16e7b4" />


<img width="420" height="335" alt="Screenshot 2026-09-15 180356" src="https://github.com/user-attachments/assets/3723bf21-c31f-44bf-8275-085771ab15ef" />


<img width="595" height="477" alt="Screenshot 2026-09-15 180405" src="https://github.com/user-attachments/assets/7adedc14-f817-4be4-8d80-382ed1ac8031" />


<img width="498" height="351" alt="Screenshot 2026-09-15 180413" src="https://github.com/user-attachments/assets/030b5e21-8d87-4148-99f6-45729f3a0320" />

<img width="1105" height="482" alt="Screenshot 2026-09-15 180423" src="https://github.com/user-attachments/assets/89e459be-35a1-4a11-9479-42a61a5a2185" />

<img width="1192" height="336" alt="Screenshot 2026-09-15 180433" src="https://github.com/user-attachments/assets/99d70164-0cd4-482e-8d93-53e6c3b69d91" />

<img width="1107" height="312" alt="Screenshot 2026-09-15 180444" src="https://github.com/user-attachments/assets/2967f7e9-6108-4c97-8b0b-5f3a73c5f277" />


<img width="1182" height="60" alt="Screenshot 2026-09-15 180451" src="https://github.com/user-attachments/assets/3c716458-25fc-4aef-acd5-50dd0f07871a" />


<img width="1146" height="62" alt="Screenshot 2026-09-15 180459" src="https://github.com/user-attachments/assets/a23f95ea-f2de-4aa6-b0e3-53abb67a5011" />

<img width="1083" height="336" alt="Screenshot 2026-09-15 180654" src="https://github.com/user-attachments/assets/e2a6adc7-fe2c-4a99-9499-c75abb7f9a08" />

<img width="1363" height="492" alt="Screenshot 2026-09-15 180715" src="https://github.com/user-attachments/assets/3d5f1146-0a47-4685-9b1c-da377052cc0a" />


<img width="943" height="692" alt="Screenshot 2026-09-15 180740" src="https://github.com/user-attachments/assets/10b05eed-2c3f-4705-a2a6-82a34287af3d" />


<img width="1100" height="668" alt="Screenshot 2026-09-15 180753" src="https://github.com/user-attachments/assets/222a5a81-8d04-4c25-945d-983e62ba2959" />

<img width="862" height="607" alt="Screenshot 2026-09-15 180804" src="https://github.com/user-attachments/assets/4154d449-c3f5-4398-8791-8b2dd450c60a" />

<img width="1043" height="401" alt="Screenshot 2026-09-15 180817" src="https://github.com/user-attachments/assets/5b4c2de7-23d1-405d-84ac-7c675a539240" />

<img width="945" height="685" alt="Screenshot 2026-09-15 180843" src="https://github.com/user-attachments/assets/0aba4a86-02c8-4ea0-9328-cd1e309b36d6" />


<img width="1056" height="487" alt="Screenshot 2026-09-15 180857" src="https://github.com/user-attachments/assets/54259fa8-2155-451f-a382-3a8c9a8d1932" />

<img width="1262" height="631" alt="Screenshot 2026-09-15 180918" src="https://github.com/user-attachments/assets/999e31cf-c198-4ff2-b08a-22bb1fe5e8a5" />

<img width="1246" height="623" alt="Screenshot 2026-09-15 180935" src="https://github.com/user-attachments/assets/528dc48b-4cc9-431e-98d0-5baf15c2445e" />

<img width="967" height="155" alt="Screenshot 2026-09-15 180946" src="https://github.com/user-attachments/assets/864a164a-67a3-4283-b147-f93dfae04c83" />

<img width="1122" height="283" alt="Screenshot 2026-09-15 180953" src="https://github.com/user-attachments/assets/5e9b316c-9065-423d-8e0e-4190202aa9cc" />

<img width="1067" height="287" alt="Screenshot 2026-09-15 181001" src="https://github.com/user-attachments/assets/aba09c87-820a-4cea-8c2d-993c44228d79" />


<img width="1078" height="310" alt="Screenshot 2026-09-15 181008" src="https://github.com/user-attachments/assets/1f6a49f5-8afc-47ec-8e8e-5aff0052ed09" />

<img width="1185" height="60" alt="Screenshot 2026-09-15 181018" src="https://github.com/user-attachments/assets/afda290a-dfbb-47f6-98d3-6d93db6a84f7" />

<img width="932" height="102" alt="Screenshot 2026-09-15 181027" src="https://github.com/user-attachments/assets/dc2370ca-fb78-4577-95d4-053f00feb4d6" />

<img width="937" height="81" alt="Screenshot 2026-09-15 181034" src="https://github.com/user-attachments/assets/9d651030-f5fc-4002-913f-a9dad07ec293" />

<img width="898" height="97" alt="Screenshot 2026-09-15 181041" src="https://github.com/user-attachments/assets/8812d033-2774-42a8-967a-f4475df67880" />

<img width="985" height="93" alt="Screenshot 2026-09-15 181048" src="https://github.com/user-attachments/assets/0c28e1b4-192f-4bba-b139-55d61d0728cf" />

<img width="1015" height="310" alt="Screenshot 2026-09-15 181058" src="https://github.com/user-attachments/assets/e0741acc-b669-4fb5-86b4-c07ad916c576" />

<img width="1082" height="312" alt="Screenshot 2026-09-15 181105" src="https://github.com/user-attachments/assets/5ceb64e7-ffe5-4b22-9747-8569d4ee23fd" />

<img width="1081" height="293" alt="Screenshot 2026-09-15 181113" src="https://github.com/user-attachments/assets/a85c7f20-fbeb-4c3d-a7c2-938620d4464a" />

<img width="961" height="470" alt="Screenshot 2026-09-15 181121" src="https://github.com/user-attachments/assets/35ea9926-2191-48f6-bd02-36e829dd90df" />

<img width="1122" height="462" alt="Screenshot 2026-09-15 181133" src="https://github.com/user-attachments/assets/61ca87c5-5e1b-4a48-8a0f-96b855c16195" />

<img width="1088" height="456" alt="Screenshot 2026-09-15 181143" src="https://github.com/user-attachments/assets/b7f04a70-4e58-47c8-b493-dedc5d6329de" />

<img width="1098" height="685" alt="Screenshot 2026-09-15 181155" src="https://github.com/user-attachments/assets/77bd37b1-386a-4d4f-9f21-8580ac1555c1" />

<img width="1095" height="487" alt="Screenshot 2026-09-15 181213" src="https://github.com/user-attachments/assets/3cd9cc56-c941-49a9-bf2b-fb655078338c" />

<img width="1081" height="662" alt="Screenshot 2026-09-15 181225" src="https://github.com/user-attachments/assets/e261b770-d24b-4104-994a-38b967924c71" />

<img width="1067" height="677" alt="Screenshot 2026-09-15 181236" src="https://github.com/user-attachments/assets/09c477c2-ce6d-4f42-b6f6-7ee2801a75aa" />


<img width="882" height="308" alt="Screenshot 2026-09-15 181250" src="https://github.com/user-attachments/assets/693c778c-191b-434f-ac28-5deb75f98dce" />

<img width="981" height="348" alt="Screenshot 2026-09-15 181303" src="https://github.com/user-attachments/assets/5772fd52-4fdd-49ff-8089-a335d85fefe1" />

<img width="1042" height="346" alt="Screenshot 2026-09-15 181310" src="https://github.com/user-attachments/assets/326c15e0-19fd-4ba1-94b3-e361be80ca27" />

<img width="1272" height="611" alt="Screenshot 2026-09-15 181331" src="https://github.com/user-attachments/assets/341fc215-d158-4b88-a342-69bf1b1daaaa" />

<img width="1257" height="600" alt="Screenshot 2026-09-15 181343" src="https://github.com/user-attachments/assets/9ae13f97-2b06-4271-8d83-00f20852b29b" />


<img width="1110" height="647" alt="Screenshot 2026-09-15 181402" src="https://github.com/user-attachments/assets/3ff3c395-f6b9-45b9-8a81-9dd23b9780ed" />

<img width="1142" height="307" alt="Screenshot 2026-09-15 181412" src="https://github.com/user-attachments/assets/24a1b99b-6667-4c32-a9cf-5fa4be0a3bbb" />

<img width="1152" height="163" alt="Screenshot 2026-09-15 181422" src="https://github.com/user-attachments/assets/091f50f7-0202-42b6-8cbd-86ce91f2d7ff" />

<img width="882" height="348" alt="Screenshot 2026-09-15 181429" src="https://github.com/user-attachments/assets/0d479832-cb9f-4ad1-83d8-310aaaffbeac" />

<img width="1001" height="325" alt="Screenshot 2026-09-15 181437" src="https://github.com/user-attachments/assets/a89b11d1-493d-4c62-92e6-c6a1031a799b" />

<img width="916" height="277" alt="Screenshot 2026-09-15 181444" src="https://github.com/user-attachments/assets/9442efeb-be74-4e73-a34d-187774d2d3a4" />

<img width="1045" height="660" alt="Screenshot 2026-09-15 181459" src="https://github.com/user-attachments/assets/100f3b3e-31ce-4a59-9ba5-6a730dd30b78" />

<img width="1108" height="192" alt="Screenshot 2026-09-15 181510" src="https://github.com/user-attachments/assets/56bfc6d7-1b81-4151-ab6f-191c2881fa28" />

**Result**

The Netflix dataset was successfully analyzed using Pandas. The experiment demonstrated various data analysis techniques such as data exploration, missing value handling, indexing, filtering, string operations, aggregation, pivot tables, hierarchical indexing, DataFrame combination, time-based analysis, and summary reporting. Meaningful insights regarding Netflix content distribution, ratings, genres, countries, and release trends were successfully obtained.
