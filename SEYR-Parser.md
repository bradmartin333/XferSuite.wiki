### Smart Sort
When the smart sort button 
![iconmonstr-idea-11-16](https://user-images.githubusercontent.com/19335151/160832358-4e3d7b27-0338-48ec-8925-9b2f49f5b328.png) 
is clicked:
1. Checked functional criteria are stored
2. Buckets are reset
3. Features are sorted in alphabetical order
4. If there is only one feature that does not contain the substring "pat", then it it put in the **Required** bucket (_Finished_)
5. Each feature is put in a bucket based on name
     * If there is a digit in the name, it is put in the **Need One** bucket
     * If there is a digit in the name and a feature in the **Need One** bucket shares part of the same name, it is added as a node to that feature
     * If the substring "pat" is in the name, the feature remains in the **Buffer** bucket
     * All other features are put in the **Required** bucket (_Finished_)