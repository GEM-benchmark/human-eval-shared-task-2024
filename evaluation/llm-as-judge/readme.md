The Gemini-1.5-Flash, GPT-4o-mini and GPT-O3-mini json files were obtained running the [GEM24_EvalLLM_OpenAI_addAPIkey.ipynb](https://github.com/GEM-benchmark/human-eval-shared-task-2024/blob/main/GEM24_EvalLLM_OpenAI_addAPIkey.ipynb) and [GEM24_EvalLLM_aiXplain_addAPIkey.ipynb](https://github.com/GEM-benchmark/human-eval-shared-task-2024/blob/main/GEM24_EvalLLM_aiXplain_addAPIkey.ipynb) Noteboooks and using:
- The human-written [reference texts](https://github.com/GEM-benchmark/human-eval-shared-task-2024/tree/main/evaluation/references).
- The [system outputs](https://github.com/GEM-benchmark/human-eval-shared-task-2024/tree/main/system_outputs/d2t_outputs_en-all).

The r1_llama_70B files were obtained by running a model locally. The files can be formatted as the ones above using Block 7 of the GEM24_D2T_utils.ipynb notebook.

The outputs were checked with the [GEM24_CheckSystemOutputs.ipynb](https://github.com/GEM-benchmark/human-eval-shared-task-2024/blob/main/GEM24_checkOutputs.ipynb) Notebook.

Important note: The numbers in the filenames below correspond to [the original IDs in the xml inputs files] minus 1! That’s because the numbering in the xmls starts from 1, while here it starts from 0.

 
