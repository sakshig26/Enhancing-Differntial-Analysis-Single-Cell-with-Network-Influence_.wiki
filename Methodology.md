Step 1: **Compute Differential Expression Analysis score**

Objective: Identify set of top genes based on Differential Expression (DE)

1. Take Single Cell Data (human) and perform DE to find out DE p-values and log fold change values of genes.
2. P-values are further used to evaluate adjusted p-values by multiple test correction method (Benjamini-Hochberg)
3. DE score is obtained:
             
           
<img width="102" alt="de_eqn" src="https://github.com/user-attachments/assets/1f9bdf5c-b7c8-4868-8988-27ba1ba39604">

             
Step 2: **Based upon threshold of adjusted p-value, genes are selected for further study**
          

Step 3: **Compute Network Influence Score**

<img width="100" alt="RWR_eq" src="https://github.com/user-attachments/assets/abbbbba2-fc12-4498-9a68-6a12547025a3">
          
Objective: Calculate average network Influence score for each gene in the network.

1. Construct knowledge graph from protein-protein interaction network by imposing single cell data onto it.
2. Run Random walk with restart RWR with each gene as seed and obtain a score to see how it influence other genes in the network.

                 <img width="82" alt="image" src="https://github.com/user-attachments/assets/204706b3-74ed-40a0-988a-7f07e1ac978f">


Step 4: Greedy Network Construction


<img width="100" alt="RWR_eq" src="https://github.com/user-attachments/assets/8db7f3eb-b9df-4f00-b007-9964bb74adc7">

                   



