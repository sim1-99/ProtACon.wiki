# Output overview

The output you get from a ProtACon run changes depending on the command executed: `on_chain` or `on_set`. Let's start.

## `on_chain` output

Being **1HPV** the PDB code of an example protein, the following files are saved during the run.

### Files

- **1HPV_residue_df.csv**

  > The data frame containing the information about the amino acids that constitute the peptide chain.

### Plots

- **1HPV_distance_and_contact.png**

  > The distance and the normalized contact maps between each couple of amino acids.

  ![1HPV_distance_and_contact](https://github.com/user-attachments/assets/2b89e87d-b1c0-4054-a140-b98dd8e291c8)

- **1HPV_binary_contact_map.png**

  > The binary thresholded contact map between each couple of amino acids.

  ![1HPV_binary_contact_map](https://github.com/user-attachments/assets/830ded3c-abdd-4c15-acd2-59a8fc365598)

- **1HPV_att_layer_30.png**

  > The attention matrices from each head of the last layer (whose head n.14 is the one that specializes in detecting contacts between residues).

  ![1HPV_att_layer_30](https://github.com/user-attachments/assets/50ea8306-6883-430a-abd9-83d1ecd38e29)

- **1HPV_att_layer_avg.png**

  > The averages of the attention matrices independently computed for each layer.

  ![1HPV_att_layer_avg](https://github.com/user-attachments/assets/f558c64a-9c9d-4558-be53-0fe7f8306a4b)

- **1HPV_att_model_avg.png**

  > The average of the layer attention averages, relative to the whole model.

  ![1HPV_att_model_avg](https://github.com/user-attachments/assets/cf88d7a8-0f59-45a7-a4ed-f3c50a3d35fc)

- **1HPV_att_to_aa.png**

  > The heatmaps of the total attention given to each amino acid.

  ![1HPV_att_to_aa](https://github.com/user-attachments/assets/2b404093-119f-44aa-9e13-d39e7f24a5c5)

- **1HPV_att_sim.png**

  > The heatmap of the attention similarity between each couple of amino acids.

  ![1HPV_att_sim](https://github.com/user-attachments/assets/60e94bc2-3fc3-4f0e-b05c-3f22d5e15325)

- **1HPV_att_align_heads.png**

  > The heatmap of the attention alignment of each head.

  ![1HPV_att_align_heads](https://github.com/user-attachments/assets/5e6101ae-ace1-438c-877d-250d7b511b56)

- **1HPV_att_align_layers.png**

  > The bar plot of the attention alignment of each layer.

  ![1HPV_att_align_layers](https://github.com/user-attachments/assets/14dd1584-a79c-4517-94b4-8d1b7abc75e2)

## `on_set` output

Beside the files and plots listed below, the output files relative to the single chains&mdash;described above&mdash;are saved as well, if the dedicated flag is specified.

### Files

- **protein_codes.txt**

  > The list of PDB codes corresponding to the proteins included in the analysis.

- **total_residue_df.csv**

  > The data frame containing the information about the amino acids that constitute the peptide chains included in the analysis.

- **PT_att_to_aa.pt**

  > The percentage of total attention given to each amino acid

- **PWT_att_to_aa.pt**

  > The percentage of total attention given to each amino acid, weighted by the occurrences of that amino acid in all the proteins of the set.

- **PH_att_to_aa.pt**

  > The percentage of attention of each head given to each amino acid.

- **att_sim_df.csv**

  > The global attention similarity between each couple of amino acids.

- **avg_head_att_align.npy**

  > The attention-contact alignment in the attention heads, averaged over the whole set of proteins.

- **avg_layer_att_align.npy**

  > The attention-contact alignment across the layers, averaged over the whole set of proteins.

### Plots

- **PT_att_to_aa.png**

  > The heatmaps of the percentage of attention given to each amino acid.

  ![PT_att_to_aa](https://github.com/user-attachments/assets/6897a753-840e-4e62-bdba-75613f3db8fb)

- **PWT_att_to_aa.png**

  > The heatmaps of the percentage of attention given to each amino acid, weighted by the occurrences of that amino acid in all the proteins of the set.

  ![PWT_att_to_aa](https://github.com/user-attachments/assets/6a88ee67-5ba6-42b5-84ed-6a245a420528)

- **PH_att_to_A.png**

  > The heatmap of the percentage of each head's attention given to the amino acid Alanine (A). An image like that is generated for every amino acid appearing in the set.

  ![PH_att_to_A](https://github.com/user-attachments/assets/e0de2068-6437-43c3-8e47-ce9f52391356)

- **att_sim.png**

  > The heatmap of the global attention similarity between each couple of amino acids.

  ![att_sim](https://github.com/user-attachments/assets/0c360004-6eaa-4668-b472-a71d3337a498)

- **avg_att_align_heads.png**

  > The heatmap of the average head attention alignment.

  ![avg_att_align_heads](https://github.com/user-attachments/assets/a52fd9cd-7a37-4834-b317-b2afefcb7b8e)

- **avg_att_align_layers.png**

  > The bar plot of the average layer attention alignment.

  ![avg_att_align_layers](https://github.com/user-attachments/assets/eb4679a4-71ee-46a0-a291-880e2d04a064)
