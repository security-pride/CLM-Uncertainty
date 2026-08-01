# CLM-Uncertainty

## Overview:
This repository contains the official implementation and experimental artifacts for our ASE 2026 paper:

**"Harnessing Uncertainty in Code Language Models: Lessons from Vulnerability Detection"**

Code Language Models (CLMs) have demonstrated promising performance in vulnerability detection; however, determining when their predictions can be trusted remains a critical challenge. This paper presents a systematic empirical study of uncertainty estimation in CLM-based vulnerability detection, investigating the effectiveness of different uncertainty estimation and enhancement techniques across diverse models and real-world vulnerability detection scenarios.

Specifically, we evaluate four calibration methods and two uncertainty-driven enhancement frameworks across eight Code Language Models ranging from 2B to 16B parameters, using 1,050 real-world projects under both in-distribution and out-of-distribution settings.

Our study provides several key findings:

- **Model-scale dependency of uncertainty estimation:** Temperature Scaling and Ensemble methods provide consistent calibration improvements, while Monte Carlo Dropout and Bayesian Low-Rank Adaptation by Backpropagation are mainly effective for medium-scale models (approximately 6B--7B parameters).

- **Importance of label-conditional uncertainty modeling:** Uncertainty-based prediction correction is effective only when considering label-specific uncertainty patterns, achieving up to 12% Macro-F1 improvement on out-of-distribution data.

- **Limitations of uncertainty-guided curriculum learning:** Ordering training samples based on uncertainty does not necessarily align with the learned decision boundary, resulting in training instability or limited improvements over standard fine-tuning.

The results reveal important limitations of directly transferring uncertainty estimation techniques from traditional discriminative models to generative Code Language Models and provide practical guidelines for building more reliable uncertainty-aware vulnerability detection systems.

## Dependencies:
We develop the codes on Windows operation system, and run the codes on Ubuntu 22.04. The runtime environment for the code is the same as that of [BLoB](https://github.com/Wang-ML-Lab/bayesian-peft). 

## Dataset:
You can find dataset files at: `bayesian_peft/database` .

## Usage:

### 1. Estimate the target LLM uncertainty based on the BLoB project.
To accomplish our goal, we developed our code based on [BLoB](https://github.com/Wang-ML-Lab/bayesian-peft).
    
     cd bayesian_peft

Explain the contents of `scripts/uncertainty_estiamtion.sh`.

Fine-tuning MLL baseline:

     dr=0
     modelwrapper=mle

	for epoch in 3
	do
    		CUDA_VISIBLE_DEVICES=$devices python run/main.py --dataset-type mcdataset --dataset $train_dataset \
    		--model-type causallm --modelwrapper $modelwrapper  --lr $lr --batch-size $batchsize --opt adamw --warmup-ratio 0.1  \
    		--max-seq-len $maxlength \
     		--nowand  \
     		--lora-r 8 --lora-alpha 16  --model $llm   \
    		--load-model-path $project_path/my_llm/$llm --lora-dropout $dr  --checkpoint --seed $seed \
     		--n-epochs $epoch  --checkpoint-dic-name epoch$epoch/$model-1
	done
     
Inference:

     	for dataset in  vulcure_vd_${data_type}_test_800 vulcure_vd_${data_type}_correct_800
	do
	for epoch in 3
	do
    	CUDA_VISIBLE_DEVICES=$devices python run/main.py --dataset-type mcdataset --dataset $train_dataset \
    	--ood-ori-dataset $dataset --model-type causallm --model $llm --modelwrapper $modelwrapper \
    	--batch-size $batchsize  --max-seq-len $maxlength  --seed $seed \
    	--lora-dropout $dr  \
    	--nowand --load-model-path $project_path/my_llm/$llm \
    	--bayes-eval-index 1 --n-epochs $epoch \
    	--load-lora-path  $project_path/bayesian_peft/checkpoints/causallm_$modelwrapper/$llm/$train_dataset/epoch$epoch/$model-1
	done
	done

Hyperparameters:

     modelwrapper: uncertainty estimation method.
               'mcdropout': MCD, 'blob': BLoB, 'deepensemble': Ensemble

### 2. MalCertain.
     cd amyexperiments/uncertainty_malcertain
     python3 uncertainty_metrics2csv.py  ## generate a uncertainty feature csv file to amyexperiments/uncertainty_malcertain/feature_csv


     python3 malcertain.py

### 3. MalTutor.
     cd amyexperiments/uncertainty_maltutor
     python3 uncertainty_metrics2csv.py  ## generate a uncertainty feature csv file to amyexperiments/uncertainty_malcertain/feature_csv


     python3 dataset_reconstruction.py    ## generate train json file to bayesian_peft/database

     
     #### train MLL LLM
	bash scripts/maltutor.sh

     
     python3 evaluate_maltutor.py


