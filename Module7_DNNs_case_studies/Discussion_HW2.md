Suresh and Guttag (2021) show that bias can enter a model at almost every stage of the machine learning life cycle, not only through bad data. Here are a few examples:

- **Historical bias:** The data correctly reflects the world, but the world itself is unfair. Amazon's hiring model learned to downgrade résumés that mentioned "women's" activities, because it was trained on ten years of hiring decisions that mostly favored men (Dastin, 2018).
- **Representation bias:** Some groups are underrepresented in the training data. Buolamwini and Gebru (2018) found that commercial gender classifiers had error rates of up to 34.7% for darker-skinned women, compared with under 1% for lighter-skinned men.
- **Measurement bias:** The label is only a proxy for what we actually care about. One healthcare algorithm used past medical costs as a stand-in for medical need. Because less money had historically been spent on Black patients, the model underestimated how sick they were (Obermeyer et al., 2019).
- **Deployment bias:** A model is used in a setting it wasn't designed for. Google's diabetic retinopathy model was accurate in the lab, but when it was deployed in clinics in Thailand, it rejected more than a fifth of the images as ungradable. Those clinics had poorer lighting and less controlled photo conditions than the ones its training images came from (Beede et al., 2020).

I think this happens because deep learning models are very good at finding patterns, but they can't tell a real signal from a historical shortcut. They optimize whatever objective we give them on whatever data we give them. Because deep models are also hard to interpret, these biases can stay hidden until the model is already making decisions about people. That's why audits broken down by subgroup and clear documentation matter as much as accuracy.

References

- Beede, E., et al. (2020). A human-centered evaluation of a deep learning system deployed in clinics for the detection of diabetic retinopathy. CHI.
- Buolamwini, J., & Gebru, T. (2018). Gender shades: Intersectional accuracy disparities in commercial gender classification. FAT\*.
- Dastin, J. (2018). Amazon scraps secret AI recruiting tool that showed bias against women. Reuters.
- Obermeyer, Z., et al. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. Science, 366, 447–453.
- Suresh, H., & Guttag, J. (2021). A framework for understanding sources of harm throughout the machine learning life cycle. EAAMO.
