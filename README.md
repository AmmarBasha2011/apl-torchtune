Last updated: 2026-12-02

# مكتبة torchtune للغة APL

الضبط الدقيق لنماذج PyTorch اللغوية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `torchtune`.

## التثبيت

```
عمار مكتبة تحميل torchtune
```

أو من داخل مشروعك:

```apl
استورد torchtune
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `torchtune`، فلازم تكون متسطبة:

```
pip install torchtune
```

## الكلمات اللي بتضيفها

**265 عنصراً عربياً** (الدوال: 231، الثوابت: 34).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نغم_تورش_ترينينج_اكتيفاتيونس_ابلي_سيليكتيف_اكتيفاتيون_تشيكبوينتينج` | `torchtune.training.activations.apply_selective_activation_checkpointing` | دالة |
| `نغم_تورش_ترينينج_اكتيفاتيونس_تشيكبوينت_غلاف` | `torchtune.training.activations.checkpoint_wrapper` | دالة |
| `نغم_تورش_ترينينج_بريسيسيون_جلب_دتيب` | `torchtune.training.precision.get_dtype` | دالة |
| `نغم_تورش_ترينينج_بريسيسيون_ضبط_افتراضي_دتيب` | `torchtune.training.precision.set_default_dtype` | دالة |
| `نغم_تورش_ترينينج_بريسيسيون_فاليدات_يكسبيكتيد_بارام_دتيب` | `torchtune.training.precision.validate_expected_param_dtype` | دالة |
| `نغم_تورش_ترينينج_بريسيسيون_فيريفي_بف_16_سوبورت` | `torchtune.training.precision.verify_bf16_support` | دالة |
| `نغم_تورش_ترينينج_بولينج_جلب_ونماسكيد_تسلسل_لينجثس` | `torchtune.training.pooling.get_unmasked_sequence_lengths` | دالة |
| `نغم_تورش_ترينينج_سيد_ضبط_سيد` | `torchtune.training.seed.set_seed` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_جلب_كوانتيزير_نمط` | `torchtune.training.quantization.get_quantizer_mode` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_سواب_لورا_لينير_ويث_قات` | `torchtune.training.quantization.swap_lora_linear_with_qat` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_صحيح_4_ويغت_فقط_QAT_كوانتيزير_مودول_سواب` | `torchtune.training.quantization.Int4WeightOnlyQATQuantizerModuleSwap` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_صحيح_4_ويغت_فقط_كوانتيزير` | `torchtune.training.quantization.Int4WeightOnlyQuantizer` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_صحيح_4_ويغت_فقط_كوانتيزير_كوانتيز` | `torchtune.training.quantization.Int4WeightOnlyQuantizer.quantize` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_صحيح_8_دين_اكت_صحيح_4_ويغت_QAT_كوانتيزير_مودول_سواب` | `torchtune.training.quantization.Int8DynActInt4WeightQATQuantizerModuleSwap` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_صحيح_8_دين_اكت_صحيح_4_ويغت_كوانتيزير` | `torchtune.training.quantization.Int8DynActInt4WeightQuantizer` | دالة |
| `نغم_تورش_ترينينج_كوانتيزاتيون_صحيح_8_دين_اكت_صحيح_4_ويغت_كوانتيزير_كوانتيز` | `torchtune.training.quantization.Int8DynActInt4WeightQuantizer.quantize` | دالة |
| `نغم_تورش_ترينينج_لر_ستشيدوليرس_جلب_كوسين_ستشيدول_ويث_وارموب` | `torchtune.training.lr_schedulers.get_cosine_schedule_with_warmup` | دالة |
| `نغم_تورش_ترينينج_لر_ستشيدوليرس_جلب_لر` | `torchtune.training.lr_schedulers.get_lr` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ML_فلو_لوجير` | `torchtune.training.metric_logging.MLFlowLogger` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ML_فلو_لوجير_أغلق` | `torchtune.training.metric_logging.MLFlowLogger.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ML_فلو_لوجير_سجل` | `torchtune.training.metric_logging.MLFlowLogger.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ML_فلو_لوجير_سجل_إعداد` | `torchtune.training.metric_logging.MLFlowLogger.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ML_فلو_لوجير_سجل_قاموس` | `torchtune.training.metric_logging.MLFlowLogger.log_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_تينسور_بورد_لوجير` | `torchtune.training.metric_logging.TensorBoardLogger` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_تينسور_بورد_لوجير_أغلق` | `torchtune.training.metric_logging.TensorBoardLogger.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_تينسور_بورد_لوجير_سجل` | `torchtune.training.metric_logging.TensorBoardLogger.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_تينسور_بورد_لوجير_سجل_إعداد` | `torchtune.training.metric_logging.TensorBoardLogger.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_تينسور_بورد_لوجير_سجل_قاموس` | `torchtune.training.metric_logging.TensorBoardLogger.log_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ديسك_لوجير` | `torchtune.training.metric_logging.DiskLogger` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ديسك_لوجير_أغلق` | `torchtune.training.metric_logging.DiskLogger.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ديسك_لوجير_سجل` | `torchtune.training.metric_logging.DiskLogger.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ديسك_لوجير_سجل_إعداد` | `torchtune.training.metric_logging.DiskLogger.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ديسك_لوجير_سجل_قاموس` | `torchtune.training.metric_logging.DiskLogger.log_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ديسك_لوجير_مسار_إلى_سجل_ملف` | `torchtune.training.metric_logging.DiskLogger.path_to_log_file` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ساف_إعداد` | `torchtune.training.metric_logging.save_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ستداوت_لوجير` | `torchtune.training.metric_logging.StdoutLogger` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ستداوت_لوجير_أغلق` | `torchtune.training.metric_logging.StdoutLogger.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ستداوت_لوجير_سجل` | `torchtune.training.metric_logging.StdoutLogger.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ستداوت_لوجير_سجل_إعداد` | `torchtune.training.metric_logging.StdoutLogger.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_ستداوت_لوجير_سجل_قاموس` | `torchtune.training.metric_logging.StdoutLogger.log_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_سطّح_قاموس` | `torchtune.training.metric_logging.flatten_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_كوميت_لوجير` | `torchtune.training.metric_logging.CometLogger` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_كوميت_لوجير_أغلق` | `torchtune.training.metric_logging.CometLogger.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_كوميت_لوجير_سجل` | `torchtune.training.metric_logging.CometLogger.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_كوميت_لوجير_سجل_إعداد` | `torchtune.training.metric_logging.CometLogger.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_كوميت_لوجير_سجل_قاموس` | `torchtune.training.metric_logging.CometLogger.log_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_متري_لوجير_ينتيرفاك` | `torchtune.training.metric_logging.MetricLoggerInterface` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_متري_لوجير_ينتيرفاك_أغلق` | `torchtune.training.metric_logging.MetricLoggerInterface.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_متري_لوجير_ينتيرفاك_سجل` | `torchtune.training.metric_logging.MetricLoggerInterface.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_متري_لوجير_ينتيرفاك_سجل_إعداد` | `torchtune.training.metric_logging.MetricLoggerInterface.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_متري_لوجير_ينتيرفاك_سجل_قاموس` | `torchtune.training.metric_logging.MetricLoggerInterface.log_dict` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_واند_B_لوجير` | `torchtune.training.metric_logging.WandBLogger` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_واند_B_لوجير_أغلق` | `torchtune.training.metric_logging.WandBLogger.close` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_واند_B_لوجير_سجل` | `torchtune.training.metric_logging.WandBLogger.log` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_واند_B_لوجير_سجل_إعداد` | `torchtune.training.metric_logging.WandBLogger.log_config` | دالة |
| `نغم_تورش_ترينينج_متري_تسجيل_واند_B_لوجير_سجل_قاموس` | `torchtune.training.metric_logging.WandBLogger.log_dict` | دالة |
| `نغم_تورش_ترينينج_ميموري_إنشاء_وبتيم_ين_بود_غلاف` | `torchtune.training.memory.create_optim_in_bwd_wrapper` | دالة |
| `نغم_تورش_ترينينج_ميموري_جلب_ميموري_إحصاءات` | `torchtune.training.memory.get_memory_stats` | دالة |
| `نغم_تورش_ترينينج_ميموري_ريجيستير_وبتيم_ين_بود_هوكس` | `torchtune.training.memory.register_optim_in_bwd_hooks` | دالة |
| `نغم_تورش_ترينينج_ميموري_سجل_ميموري_إحصاءات` | `torchtune.training.memory.log_memory_stats` | دالة |
| `نغم_تورش_ترينينج_ميموري_ضبط_اكتيفاتيون_تشيكبوينتينج` | `torchtune.training.memory.set_activation_checkpointing` | دالة |
| `نغم_تورش_ترينينج_ميموري_كلينوب_قبل_ترينينج` | `torchtune.training.memory.cleanup_before_training` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف` | `torchtune.training.memory.OptimizerInBackwardWrapper` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف_جلب_آخر_لر` | `torchtune.training.memory.OptimizerInBackwardWrapper.get_last_lr` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف_جلب_وبتيم_مفتاح` | `torchtune.training.memory.OptimizerInBackwardWrapper.get_optim_key` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف_حالة_قاموس` | `torchtune.training.memory.OptimizerInBackwardWrapper.state_dict` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف_حمّل_حالة_قاموس` | `torchtune.training.memory.OptimizerInBackwardWrapper.load_state_dict` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف_ستيب_لر_ستشيدولير` | `torchtune.training.memory.OptimizerInBackwardWrapper.step_lr_scheduler` | دالة |
| `نغم_تورش_ترينينج_ميموري_وبتيميزير_ين_باكوارد_غلاف_ضبط_لر_ستشيدولير` | `torchtune.training.memory.OptimizerInBackwardWrapper.set_lr_scheduler` | دالة |
| `نغم_تورش_رلهف_تسلسل_بروسيسينج_ترونكات_تسلسل_عند_أول_إيقاف_توكين` | `torchtune.rlhf.sequence_processing.truncate_sequence_at_first_stop_token` | دالة |
| `نغم_تورش_رلهف_تسلسل_بروسيسينج_ترونكات_تسلسل_فور_لوجبروبس` | `torchtune.rlhf.sequence_processing.truncate_sequence_for_logprobs` | دالة |
| `نغم_تورش_رلهف_تسلسل_بروسيسينج_جلب_باتش_سجل_بروبس` | `torchtune.rlhf.sequence_processing.get_batch_log_probs` | دالة |
| `نغم_تورش_رلهف_تسلسل_بروسيسينج_لوجيتس_إلى_لوجبروبس` | `torchtune.rlhf.sequence_processing.logits_to_logprobs` | دالة |
| `نغم_تورش_رلهف_ريواردس_جلب_ريوارد_بينالتي_ماسك` | `torchtune.rlhf.rewards.get_reward_penalty_mask` | دالة |
| `نغم_تورش_رلهف_ريواردس_جلب_ريواردس_بو` | `torchtune.rlhf.rewards.get_rewards_ppo` | دالة |
| `نغم_تورش_رلهف_ريواردس_ماسكيد_فار` | `torchtune.rlhf.rewards.masked_var` | دالة |
| `نغم_تورش_رلهف_ريواردس_ماسكيد_متوسط` | `torchtune.rlhf.rewards.masked_mean` | دالة |
| `نغم_تورش_رلهف_ريواردس_وهيتين` | `torchtune.rlhf.rewards.whiten` | دالة |
| `نغم_تورش_رلهف_ريواردس_يستيمات_ادفانتاجيس` | `torchtune.rlhf.rewards.estimate_advantages` | دالة |
| `نغم_تورش_رلهف_لوس_بو_PPO_لوس` | `torchtune.rlhf.loss.ppo.PPOLoss` | دالة |
| `نغم_تورش_رلهف_لوس_بو_PPO_لوس_فوروارد` | `torchtune.rlhf.loss.ppo.PPOLoss.forward` | دالة |
| `نغم_تورش_رلهف_لوس_دبو_DPO_لوس` | `torchtune.rlhf.loss.dpo.DPOLoss` | دالة |
| `نغم_تورش_رلهف_لوس_دبو_DPO_لوس_فوروارد` | `torchtune.rlhf.loss.dpo.DPOLoss.forward` | دالة |
| `نغم_تورش_رلهف_لوس_دبو_RSO_لوس` | `torchtune.rlhf.loss.dpo.RSOLoss` | دالة |
| `نغم_تورش_رلهف_لوس_دبو_RSO_لوس_فوروارد` | `torchtune.rlhf.loss.dpo.RSOLoss.forward` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_FT_ريسيب_ينتيرفاك` | `torchtune.recipe_interfaces.FTRecipeInterface` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_FT_ريسيب_ينتيرفاك_ترين` | `torchtune.recipe_interfaces.FTRecipeInterface.train` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_FT_ريسيب_ينتيرفاك_حمّل_تشيكبوينت` | `torchtune.recipe_interfaces.FTRecipeInterface.load_checkpoint` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_FT_ريسيب_ينتيرفاك_ساف_تشيكبوينت` | `torchtune.recipe_interfaces.FTRecipeInterface.save_checkpoint` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_FT_ريسيب_ينتيرفاك_سيتوب` | `torchtune.recipe_interfaces.FTRecipeInterface.setup` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_FT_ريسيب_ينتيرفاك_كلينوب` | `torchtune.recipe_interfaces.FTRecipeInterface.cleanup` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_يفال_ريسيب_ينتيرفاك` | `torchtune.recipe_interfaces.EvalRecipeInterface` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_يفال_ريسيب_ينتيرفاك_حمّل_تشيكبوينت` | `torchtune.recipe_interfaces.EvalRecipeInterface.load_checkpoint` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_يفال_ريسيب_ينتيرفاك_سيتوب` | `torchtune.recipe_interfaces.EvalRecipeInterface.setup` | دالة |
| `نغم_تورش_ريسيب_ينتيرفاسيس_يفال_ريسيب_ينتيرفاك_يفالوات` | `torchtune.recipe_interfaces.EvalRecipeInterface.evaluate` | دالة |
| `نغم_تورش_مودوليس_اتينتيون_مولتي_رأس_اتينتيون` | `torchtune.modules.attention.MultiHeadAttention` | دالة |
| `نغم_تورش_مودوليس_اتينتيون_مولتي_رأس_اتينتيون_ريسيت_ذاكرة_مؤقتة` | `torchtune.modules.attention.MultiHeadAttention.reset_cache` | دالة |
| `نغم_تورش_مودوليس_اتينتيون_مولتي_رأس_اتينتيون_سيتوب_ذاكرة_مؤقتة` | `torchtune.modules.attention.MultiHeadAttention.setup_cache` | دالة |
| `نغم_تورش_مودوليس_اتينتيون_مولتي_رأس_اتينتيون_فوروارد` | `torchtune.modules.attention.MultiHeadAttention.forward` | دالة |
| `نغم_تورش_مودوليس_اتينتيون_وتيلس_إنشاء_بلوك_كاوسال_ماسك` | `torchtune.modules.attention_utils.create_block_causal_mask` | دالة |
| `نغم_تورش_مودوليس_اتينتيون_وتيلس_باكيد_بلوك_كاوسال_ماسك` | `torchtune.modules.attention_utils.packed_block_causal_mask` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_روتاري_بوسيتيونال_يمبيدينجس` | `torchtune.modules.position_embeddings.RotaryPositionalEmbeddings` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_روتاري_بوسيتيونال_يمبيدينجس_بويلد_روب_ذاكرة_مؤقتة` | `torchtune.modules.position_embeddings.RotaryPositionalEmbeddings.build_rope_cache` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_روتاري_بوسيتيونال_يمبيدينجس_روب_ينيت` | `torchtune.modules.position_embeddings.RotaryPositionalEmbeddings.rope_init` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_روتاري_بوسيتيونال_يمبيدينجس_فوروارد` | `torchtune.modules.position_embeddings.RotaryPositionalEmbeddings.forward` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_فيسيون_روتاري_بوسيتيونال_يمبيدينجس` | `torchtune.modules.position_embeddings.VisionRotaryPositionalEmbeddings` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_فيسيون_روتاري_بوسيتيونال_يمبيدينجس_بويلد_روب_ذاكرة_مؤقتة` | `torchtune.modules.position_embeddings.VisionRotaryPositionalEmbeddings.build_rope_cache` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_فيسيون_روتاري_بوسيتيونال_يمبيدينجس_روب_ينيت` | `torchtune.modules.position_embeddings.VisionRotaryPositionalEmbeddings.rope_init` | دالة |
| `نغم_تورش_مودوليس_بوسيتيون_يمبيدينجس_فيسيون_روتاري_بوسيتيونال_يمبيدينجس_فوروارد` | `torchtune.modules.position_embeddings.VisionRotaryPositionalEmbeddings.forward` | دالة |
| `نغم_تورش_مودوليس_بيفت_دورا_دو_RA_لينير` | `torchtune.modules.peft.dora.DoRALinear` | دالة |
| `نغم_تورش_مودوليس_بيفت_دورا_دو_RA_لينير_إلى_يمبتي` | `torchtune.modules.peft.dora.DoRALinear.to_empty` | دالة |
| `نغم_تورش_مودوليس_بيفت_دورا_دو_RA_لينير_ادابتير_بارامس` | `torchtune.modules.peft.dora.DoRALinear.adapter_params` | دالة |
| `نغم_تورش_مودوليس_بيفت_دورا_دو_RA_لينير_فوروارد` | `torchtune.modules.peft.dora.DoRALinear.forward` | دالة |
| `نغم_تورش_مودوليس_بيفت_دورا_دو_RA_لينير_ينيتياليز_باراميتيرس` | `torchtune.modules.peft.dora.DoRALinear.initialize_parameters` | دالة |
| `نغم_تورش_مودوليس_بيفت_دورا_دو_RA_لينير_ينيتياليز_دورا_ماجنيتود` | `torchtune.modules.peft.dora.DoRALinear.initialize_dora_magnitude` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_QAT_لو_RA_لينير` | `torchtune.modules.peft.lora.QATLoRALinear` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_QAT_لو_RA_لينير_فروم_لورا_لينير` | `torchtune.modules.peft.lora.QATLoRALinear.from_lora_linear` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_QAT_لو_RA_لينير_فوروارد` | `torchtune.modules.peft.lora.QATLoRALinear.forward` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_لو_RA_لينير` | `torchtune.modules.peft.lora.LoRALinear` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_لو_RA_لينير_إلى_يمبتي` | `torchtune.modules.peft.lora.LoRALinear.to_empty` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_لو_RA_لينير_ادابتير_بارامس` | `torchtune.modules.peft.lora.LoRALinear.adapter_params` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_لو_RA_لينير_فوروارد` | `torchtune.modules.peft.lora.LoRALinear.forward` | دالة |
| `نغم_تورش_مودوليس_بيفت_لورا_لو_RA_لينير_ينيتياليز_باراميتيرس` | `torchtune.modules.peft.lora.LoRALinear.initialize_parameters` | دالة |
| `نغم_تورش_مودوليس_تانه_جات_تانه_جات` | `torchtune.modules.tanh_gate.TanhGate` | دالة |
| `نغم_تورش_مودوليس_تانه_جات_تانه_جات_فوروارد` | `torchtune.modules.tanh_gate.TanhGate.forward` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمس_فيسيون_وتيلس_تيل_كروب_تيل_كروب` | `torchtune.modules.transforms.vision_utils.tile_crop.tile_crop` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمس_فيسيون_وتيلس_جلب_كانفاس_بيست_فيت_جد_سوبورتيد_ريسولوتيونس` | `torchtune.modules.transforms.vision_utils.get_canvas_best_fit.find_supported_resolutions` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمس_فيسيون_وتيلس_جلب_كانفاس_بيست_فيت_جلب_كانفاس_بيست_فيت` | `torchtune.modules.transforms.vision_utils.get_canvas_best_fit.get_canvas_best_fit` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمس_فيسيون_وتيلس_جلب_ينسكريبيد_حجم_جلب_ينسكريبيد_حجم` | `torchtune.modules.transforms.vision_utils.get_inscribed_size.get_inscribed_size` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمس_فيسيون_وتيلس_حشو_ديم_إلى_حجم_حشو_ديم_إلى_حجم` | `torchtune.modules.transforms.vision_utils.pad_dim_to_size.pad_dim_to_size` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمس_فيسيون_وتيلس_ريسيز_ويث_حشو_ريسيز_ويث_حشو` | `torchtune.modules.transforms.vision_utils.resize_with_pad.resize_with_pad` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير` | `torchtune.modules.transformer.TransformerDecoder` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_ريسيت_كاتشيس` | `torchtune.modules.transformer.TransformerDecoder.reset_caches` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_سيتوب_كاتشيس` | `torchtune.modules.transformer.TransformerDecoder.setup_caches` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_ضبط_نوم_اوتبوت_تشونكس` | `torchtune.modules.transformer.TransformerDecoder.set_num_output_chunks` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_فوروارد` | `torchtune.modules.transformer.TransformerDecoder.forward` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_كاتشيس_ار_سيتوب` | `torchtune.modules.transformer.TransformerDecoder.caches_are_setup` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_كاتشيس_ار_ينابليد` | `torchtune.modules.transformer.TransformerDecoder.caches_are_enabled` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_مقطّع_اوتبوت` | `torchtune.modules.transformer.TransformerDecoder.chunked_output` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_ديكودير_ونيمبيد` | `torchtune.modules.transformer.TransformerDecoder.unembed` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_سيلف_اتينتيون_لير` | `torchtune.modules.transformer.TransformerSelfAttentionLayer` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_سيلف_اتينتيون_لير_ريسيت_ذاكرة_مؤقتة` | `torchtune.modules.transformer.TransformerSelfAttentionLayer.reset_cache` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_سيلف_اتينتيون_لير_سيتوب_كاتشيس` | `torchtune.modules.transformer.TransformerSelfAttentionLayer.setup_caches` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_سيلف_اتينتيون_لير_فوروارد` | `torchtune.modules.transformer.TransformerSelfAttentionLayer.forward` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_سيلف_اتينتيون_لير_كاتشيس_ار_سيتوب` | `torchtune.modules.transformer.TransformerSelfAttentionLayer.caches_are_setup` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_سيلف_اتينتيون_لير_كاتشيس_ار_ينابليد` | `torchtune.modules.transformer.TransformerSelfAttentionLayer.caches_are_enabled` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_كروس_اتينتيون_لير` | `torchtune.modules.transformer.TransformerCrossAttentionLayer` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_كروس_اتينتيون_لير_ريسيت_ذاكرة_مؤقتة` | `torchtune.modules.transformer.TransformerCrossAttentionLayer.reset_cache` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_كروس_اتينتيون_لير_سيتوب_كاتشيس` | `torchtune.modules.transformer.TransformerCrossAttentionLayer.setup_caches` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_كروس_اتينتيون_لير_فوروارد` | `torchtune.modules.transformer.TransformerCrossAttentionLayer.forward` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_كروس_اتينتيون_لير_كاتشيس_ار_سيتوب` | `torchtune.modules.transformer.TransformerCrossAttentionLayer.caches_are_setup` | دالة |
| `نغم_تورش_مودوليس_ترانسفورمير_ترانسفورمير_كروس_اتينتيون_لير_كاتشيس_ار_ينابليد` | `torchtune.modules.transformer.TransformerCrossAttentionLayer.caches_are_enabled` | دالة |
| `نغم_تورش_مودوليس_تيد_لينير_تيد_لينير` | `torchtune.modules.tied_linear.TiedLinear` | دالة |
| `نغم_تورش_مودوليس_تيد_لينير_لينير` | `torchtune.modules.tied_linear.Linear` | دالة |
| `نغم_تورش_مودوليس_تيد_لينير_لينير_فوروارد` | `torchtune.modules.tied_linear.Linear.forward` | دالة |
| `نغم_تورش_مودوليس_رمس_نورم_RMS_نورم` | `torchtune.modules.rms_norm.RMSNorm` | دالة |
| `نغم_تورش_مودوليس_رمس_نورم_RMS_نورم_فوروارد` | `torchtune.modules.rms_norm.RMSNorm.forward` | دالة |
| `نغم_تورش_مودوليس_فق_يمبيدينجس_فيكتور_كوانتيزيد_يمبيدينجس` | `torchtune.modules.vq_embeddings.VectorQuantizedEmbeddings` | دالة |
| `نغم_تورش_مودوليس_فق_يمبيدينجس_فيكتور_كوانتيزيد_يمبيدينجس_ديكود` | `torchtune.modules.vq_embeddings.VectorQuantizedEmbeddings.decode` | دالة |
| `نغم_تورش_مودوليس_فق_يمبيدينجس_فيكتور_كوانتيزيد_يمبيدينجس_فوروارد` | `torchtune.modules.vq_embeddings.VectorQuantizedEmbeddings.forward` | دالة |
| `نغم_تورش_مودوليس_فق_يمبيدينجس_فيكتور_كوانتيزيد_يمبيدينجس_يكسترا_ريبر` | `torchtune.modules.vq_embeddings.VectorQuantizedEmbeddings.extra_repr` | دالة |
| `نغم_تورش_مودوليس_فيد_فوروارد_فيد_فوروارد` | `torchtune.modules.feed_forward.FeedForward` | دالة |
| `نغم_تورش_مودوليس_فيد_فوروارد_فيد_فوروارد_فوروارد` | `torchtune.modules.feed_forward.FeedForward.forward` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_CLS_بروجيكتيون` | `torchtune.modules.vision_transformer.CLSProjection` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_CLS_بروجيكتيون_فوروارد` | `torchtune.modules.vision_transformer.CLSProjection.forward` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_CLS_يمبيدينج` | `torchtune.modules.vision_transformer.CLSEmbedding` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_CLS_يمبيدينج_فوروارد` | `torchtune.modules.vision_transformer.CLSEmbedding.forward` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_فيسيون_ترانسفورمير` | `torchtune.modules.vision_transformer.VisionTransformer` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_فيسيون_ترانسفورمير_جلب_يماج_توكينس_بير_تيل` | `torchtune.modules.vision_transformer.VisionTransformer.get_image_tokens_per_tile` | دالة |
| `نغم_تورش_مودوليس_فيسيون_ترانسفورمير_فيسيون_ترانسفورمير_فوروارد` | `torchtune.modules.vision_transformer.VisionTransformer.forward` | دالة |
| `نغم_تورش_مودوليس_كف_ذاكرة_مؤقتة_KV_ذاكرة_مؤقتة` | `torchtune.modules.kv_cache.KVCache` | دالة |
| `نغم_تورش_مودوليس_كف_ذاكرة_مؤقتة_KV_ذاكرة_مؤقتة_حدّث` | `torchtune.modules.kv_cache.KVCache.update` | دالة |
| `نغم_تورش_مودوليس_كف_ذاكرة_مؤقتة_KV_ذاكرة_مؤقتة_ريسيت` | `torchtune.modules.kv_cache.KVCache.reset` | دالة |
| `نغم_تورش_مودوليس_كومون_وتيلس_احذف_كف_كاتشيس` | `torchtune.modules.common_utils.delete_kv_caches` | دالة |
| `نغم_تورش_مودوليس_كومون_وتيلس_ديسابل_كف_ذاكرة_مؤقتة` | `torchtune.modules.common_utils.disable_kv_cache` | دالة |
| `نغم_تورش_مودوليس_كومون_وتيلس_ريباراميتريز_اس_دتيب_حالة_قاموس_بوست_هوك` | `torchtune.modules.common_utils.reparametrize_as_dtype_state_dict_post_hook` | دالة |
| `نغم_تورش_مودوليس_كومون_وتيلس_شريحة_نص_إلى_اري` | `torchtune.modules.common_utils.slice_str_to_array` | دالة |
| `نغم_تورش_مودوليس_كومون_وتيلس_لوكال_كف_ذاكرة_مؤقتة` | `torchtune.modules.common_utils.local_kv_cache` | دالة |
| `نغم_تورش_مودوليس_لو_بريسيسيون_نف_4_لينير_فروزين_NF_4_لينير` | `torchtune.modules.low_precision.nf4_linear.FrozenNF4Linear` | دالة |
| `نغم_تورش_مودوليس_لو_بريسيسيون_نف_4_لينير_فروزين_NF_4_لينير_فوروارد` | `torchtune.modules.low_precision.nf4_linear.FrozenNF4Linear.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_سي_مقطّع_اوتبوت_لوس_CE_ويث_مقطّع_اوتبوت_لوس` | `torchtune.modules.loss.ce_chunked_output_loss.CEWithChunkedOutputLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_سي_مقطّع_اوتبوت_لوس_CE_ويث_مقطّع_اوتبوت_لوس_فوروارد` | `torchtune.modules.loss.ce_chunked_output_loss.CEWithChunkedOutputLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_سي_مقطّع_اوتبوت_لوس_CE_ويث_مقطّع_اوتبوت_لوس_كومبوت_كروس_ينتروبي` | `torchtune.modules.loss.ce_chunked_output_loss.CEWithChunkedOutputLoss.compute_cross_entropy` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_اعكس_KL_لوس` | `torchtune.modules.loss.kd_losses.ReverseKLLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_اعكس_KL_لوس_فوروارد` | `torchtune.modules.loss.kd_losses.ReverseKLLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_اعكس_KL_ويث_مقطّع_اوتبوت_لوس` | `torchtune.modules.loss.kd_losses.ReverseKLWithChunkedOutputLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_اعكس_KL_ويث_مقطّع_اوتبوت_لوس_فوروارد` | `torchtune.modules.loss.kd_losses.ReverseKLWithChunkedOutputLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_فوروارد_KL_لوس` | `torchtune.modules.loss.kd_losses.ForwardKLLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_فوروارد_KL_لوس_فوروارد` | `torchtune.modules.loss.kd_losses.ForwardKLLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_فوروارد_KL_ويث_مقطّع_اوتبوت_لوس` | `torchtune.modules.loss.kd_losses.ForwardKLWithChunkedOutputLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_فوروارد_KL_ويث_مقطّع_اوتبوت_لوس_فوروارد` | `torchtune.modules.loss.kd_losses.ForwardKLWithChunkedOutputLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_متماثل_KL_لوس` | `torchtune.modules.loss.kd_losses.SymmetricKLLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_متماثل_KL_لوس_فوروارد` | `torchtune.modules.loss.kd_losses.SymmetricKLLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_متماثل_KL_ويث_مقطّع_اوتبوت_لوس` | `torchtune.modules.loss.kd_losses.SymmetricKLWithChunkedOutputLoss` | دالة |
| `نغم_تورش_مودوليس_لوس_كد_لوسيس_متماثل_KL_ويث_مقطّع_اوتبوت_لوس_فوروارد` | `torchtune.modules.loss.kd_losses.SymmetricKLWithChunkedOutputLoss.forward` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_بريبار_لير_دروباوت` | `torchtune.modules.layer_dropout.prepare_layer_dropout` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_جلب_سكال` | `torchtune.modules.layer_dropout.get_scale` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع` | `torchtune.modules.layer_dropout.ScaleType` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_لير_دروباوت` | `torchtune.modules.layer_dropout.LayerDropout` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_لير_دروباوت_فوروارد` | `torchtune.modules.layer_dropout.LayerDropout.forward` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_مودول_لير_دروباوت_غلاف` | `torchtune.modules.layer_dropout.ModuleLayerDropoutWrapper` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_مودول_لير_دروباوت_غلاف_حالة_قاموس` | `torchtune.modules.layer_dropout.ModuleLayerDropoutWrapper.state_dict` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_مودول_لير_دروباوت_غلاف_حمّل_حالة_قاموس` | `torchtune.modules.layer_dropout.ModuleLayerDropoutWrapper.load_state_dict` | دالة |
| `نغم_تورش_مودوليس_لير_دروباوت_مودول_لير_دروباوت_غلاف_فوروارد` | `torchtune.modules.layer_dropout.ModuleLayerDropoutWrapper.forward` | دالة |
| `نغم_تورش_مودوليس_لير_نورم_فب_32_لير_نورم` | `torchtune.modules.layer_norm.Fp32LayerNorm` | دالة |
| `نغم_تورش_مودوليس_لير_نورم_فب_32_لير_نورم_فوروارد` | `torchtune.modules.layer_norm.Fp32LayerNorm.forward` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_جرادوال_يرلي_يكسيت_كوريكولوم` | `torchtune.modules.early_exit_loss.GradualEarlyExitCurriculum` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_جرادوال_يرلي_يكسيت_كوريكولوم_ستيب` | `torchtune.modules.early_exit_loss.GradualEarlyExitCurriculum.step` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_روتاتيونال_يرلي_يكسيت_كوريكولوم` | `torchtune.modules.early_exit_loss.RotationalEarlyExitCurriculum` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_روتاتيونال_يرلي_يكسيت_كوريكولوم_ستيب` | `torchtune.modules.early_exit_loss.RotationalEarlyExitCurriculum.step` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_سقرت_ل_لوس_سكال` | `torchtune.modules.early_exit_loss.sqrt_l_loss_scale` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_لينير_ل_لوس_سكال` | `torchtune.modules.early_exit_loss.linear_l_loss_scale` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_مجموع_ل_لوس_سكال` | `torchtune.modules.early_exit_loss.sum_l_loss_scale` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_ونيفورم_لوس_سكال` | `torchtune.modules.early_exit_loss.uniform_loss_scale` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_يرلي_يكسيت_كوريكولوم` | `torchtune.modules.early_exit_loss.EarlyExitCurriculum` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_يرلي_يكسيت_كوريكولوم_جلب` | `torchtune.modules.early_exit_loss.EarlyExitCurriculum.get` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_يرلي_يكسيت_كوريكولوم_ستيب` | `torchtune.modules.early_exit_loss.EarlyExitCurriculum.step` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_يرلي_يكسيت_لوس` | `torchtune.modules.early_exit_loss.early_exit_loss` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_ينف_سقرت_ل_لوس_سكال` | `torchtune.modules.early_exit_loss.inv_sqrt_l_loss_scale` | دالة |
| `نغم_تورش_مودوليس_يرلي_يكسيت_لوس_ينف_ل_لوس_سكال` | `torchtune.modules.early_exit_loss.inv_l_loss_scale` | دالة |
| `نغم_تورش_موديلس_جيما_جيما_نورم_يمبيدينج_جيما_نورم_يمبيدينجس` | `torchtune.models.gemma.gemma_norm_embedding.GemmaNormEmbeddings` | دالة |
| `نغم_تورش_موديلس_جيما_جيما_نورم_يمبيدينج_جيما_نورم_يمبيدينجس_فوروارد` | `torchtune.models.gemma.gemma_norm_embedding.GemmaNormEmbeddings.forward` | دالة |
| `نغم_تورش_موديلس_جيما_رمس_نورم_جيما_RMS_نورم` | `torchtune.models.gemma.rms_norm.GemmaRMSNorm` | دالة |
| `نغم_تورش_موديلس_جيما_رمس_نورم_جيما_RMS_نورم_فوروارد` | `torchtune.models.gemma.rms_norm.GemmaRMSNorm.forward` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_تون_إلى_بيفت_ادابتير_إعداد` | `torchtune.models.convert_weights.tune_to_peft_adapter_config` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_تون_إلى_بيفت_ادابتير_ويغتس` | `torchtune.models.convert_weights.tune_to_peft_adapter_weights` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_تون_إلى_ميتا` | `torchtune.models.convert_weights.tune_to_meta` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_تون_إلى_هف` | `torchtune.models.convert_weights.tune_to_hf` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_جلب_مابيد_مفتاح` | `torchtune.models.convert_weights.get_mapped_key` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_ميتا_إلى_تون` | `torchtune.models.convert_weights.meta_to_tune` | دالة |
| `نغم_تورش_موديلس_كونفيرت_ويغتس_هف_إلى_تون` | `torchtune.models.convert_weights.hf_to_tune` | دالة |
| `نغم_تورش_بيانات_CROSS_ينتروبي_يجنور_IDX` | `torchtune.data.CROSS_ENTROPY_IGNORE_IDX` | ثابت |
| `نغم_تورش_ترينينج_MAX_STEPS_KEY` | `torchtune.training.MAX_STEPS_KEY` | ثابت |
| `نغم_تورش_ترينينج_MODEL_KEY` | `torchtune.training.MODEL_KEY` | ثابت |
| `نغم_تورش_ترينينج_OPT_KEY` | `torchtune.training.OPT_KEY` | ثابت |
| `نغم_تورش_ترينينج_RNG_KEY` | `torchtune.training.RNG_KEY` | ثابت |
| `نغم_تورش_ترينينج_SEED_KEY` | `torchtune.training.SEED_KEY` | ثابت |
| `نغم_تورش_ترينينج_STEPS_KEY` | `torchtune.training.STEPS_KEY` | ثابت |
| `نغم_تورش_ترينينج_TOTAL_يبوتشس_KEY` | `torchtune.training.TOTAL_EPOCHS_KEY` | ثابت |
| `نغم_تورش_ترينينج_ادابتير_KEY` | `torchtune.training.ADAPTER_KEY` | ثابت |
| `نغم_تورش_ترينينج_ادابتير_إعداد` | `torchtune.training.ADAPTER_CONFIG` | ثابت |
| `نغم_تورش_ترينينج_افتراضي_بروفيل_DIR` | `torchtune.training.DEFAULT_PROFILE_DIR` | ثابت |
| `نغم_تورش_ترينينج_بروفيلير_KEY` | `torchtune.training.PROFILER_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_MAX_STEPS_KEY` | `torchtune.training.checkpointing.MAX_STEPS_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_MODEL_KEY` | `torchtune.training.checkpointing.MODEL_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_OPT_KEY` | `torchtune.training.checkpointing.OPT_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_RNG_KEY` | `torchtune.training.checkpointing.RNG_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_SEED_KEY` | `torchtune.training.checkpointing.SEED_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_STEPS_KEY` | `torchtune.training.checkpointing.STEPS_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_TOTAL_يبوتشس_KEY` | `torchtune.training.checkpointing.TOTAL_EPOCHS_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_ادابتير_KEY` | `torchtune.training.checkpointing.ADAPTER_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_ادابتير_إعداد` | `torchtune.training.checkpointing.ADAPTER_CONFIG` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_داتالودير_KEY` | `torchtune.training.checkpointing.DATALOADER_KEY` | ثابت |
| `نغم_تورش_ترينينج_تشيكبوينتينج_يبوتشس_KEY` | `torchtune.training.checkpointing.EPOCHS_KEY` | ثابت |
| `نغم_تورش_ترينينج_داتالودير_KEY` | `torchtune.training.DATALOADER_KEY` | ثابت |
| `نغم_تورش_ترينينج_ميموري_افتراضي_LOG_ميساج` | `torchtune.training.memory.DEFAULT_LOG_MESSAGE` | ثابت |
| `نغم_تورش_ترينينج_يبوتشس_KEY` | `torchtune.training.EPOCHS_KEY` | ثابت |
| `نغم_تورش_رلهف_تسلسل_بروسيسينج_CROSS_ينتروبي_يجنور_IDX` | `torchtune.rlhf.sequence_processing.CROSS_ENTROPY_IGNORE_IDX` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_EXP` | `torchtune.modules.layer_dropout.ScaleType.EXP` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_LOG` | `torchtune.modules.layer_dropout.ScaleType.LOG` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_SIN` | `torchtune.modules.layer_dropout.ScaleType.SIN` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_STEP` | `torchtune.modules.layer_dropout.ScaleType.STEP` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_سيجمويد` | `torchtune.modules.layer_dropout.ScaleType.SIGMOID` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_لينير` | `torchtune.modules.layer_dropout.ScaleType.LINEAR` | ثابت |
| `نغم_تورش_مودوليس_لير_دروباوت_سكال_نوع_ونيفورم` | `torchtune.modules.layer_dropout.ScaleType.UNIFORM` | ثابت |
