
The reference files contain one reference per datapoint, for human evaluation. For D2T-1-FA_en, we select randomly one of the original WebNLG20 references; for the other datasets, one reference per input was created for the task.

0-references_D2T-1-FA_en.txt was created automatically with a cell of the WebNLG notebook.

The whole code, in case the notebook gets reorganised:

#@title Extract one reference text per input in the test data
import random
import codecs

! pip install datasets
from datasets import load_dataset
webnlg_2020 = load_dataset('web_nlg', 'release_v3.0_en')

def load_webnlg(webnlg, split):
  "Gets the mtriples and the verbalisations"
  dataset = []
  for sample in webnlg[split]:
    # if sample['size'] == 1:
    # Next line is to get additional annotations from enhanced webnlg
    # dataset.append([sample['modified_triple_sets']['mtriple_set'][0], sample['lex']['text'], sample['lex']['sorted_triple_sets'], sample['lex']['template']])
    dataset.append([sample['modified_triple_sets']['mtriple_set'][0], sample['lex']['text']])
  return dataset

dataset_20_test = load_webnlg(webnlg_2020, 'test')

random.seed(42)

with codecs.open('0-references_D2T-1-FA_en.txt', 'w', 'utf-8') as fo:
  # The test data on HuggingFace contains first the D2T data and then the Text-to-Triple data
  for dtp_test in dataset_20_test[:1779]:
    # Get the number of reference texts for each data point
    num_refs = len(dtp_test[1])
    # Get a random number within the range of the number of texts
    id_select = random.randint(0, num_refs-1)
    # print(num_refs, id_select)
    fo.write(dtp_test[1][id_select])
    fo.write('\n')
