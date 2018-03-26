# convert agrgt as category, and id has the same value for same category 
temp=ts
temp['id'] = pd.Series(temp['agrgt']).astype('category').cat.codes
# numbering starts from 0 in pandas, now add 1 so that numbering starts from 1 
temp.sort_values(by=['id'],ascending=[True],inplace = True)
temp['id'] = temp['id'].apply(lambda x: x+1)

# select agrgt where the num of business names in each category range from 750 to 2500
# we found 250 agrgt 
cnt = temp.groupby('id').count().reset_index()
cnt.drop(cnt.columns[[2,3]], axis=1, inplace=True)
cnt.columns=['id','Count']
counts = cnt.loc[(cnt.Count > 600) & (cnt.Count <= 2500)]
len(counts)
new = temp.loc[temp['id'].isin(counts['id'])]
len(new)
del new['id']
# randomly get 20% of data from 'new' file for testing
test = new.sample(frac=0.2)

# remove test set from train set by finding common scrub and make another file named as uniq (testset)
common = new.merge(test,on=['scrub'])
uniq = new[(~new.scrub.isin(common.scrub))]

import scipy
from scipy.sparse import coo_matrix, hstack
#merge all - dtm_ctgy_df, dtm_chn_df, dtm_train_df
dtm_final_train = hstack([dtm_bigram_train, dtm_chn_df, dtm_ctgy_df,dtm_mcc_df])
