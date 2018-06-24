# 6ª Tarefa de Recrutamento

### Intro

Esta tarefa será importante para o vosso estudo sobre FEM aplicado à análise electromagnética em motores eléctricos. 
O objectivo será avaliar o vosso conhecimento e a eficácia das sessões referentes ao mini-curso de COMSOL.


----------------------

## Estudo Estacionário

*1. Faça um estudo em estacionário (geometria sugerida) com:* 
  
    1.1 "Form Assembly"
    
    1.2 "Form Union" 

> *Tips*
> - https://www.comsol.com/video/form-union-form-assembly-geometry-finalization-methods
> - https://www.youtube.com/watch?v=MfSvo7kTQZk

*2. Compare o resultado do exercício anterior com geometrias criadas através de "Form Assembly" e Form Union".*


*3. Introduza um nova curva BH (característica do material) nos domínios que correspondem  à parte "activa" da geometria.*
> **Note:**
> -  O material a ser estudado trata-se de uma liga homorfa Fe3.2wt%Si: [FeCl2/[Py1,4]TfO ](http://pubs.rsc.org/en/content/articlehtml/2014/cp/c4cp00613e)
> - Para recolherem informação da curva BH/HB podem usar [GetData](http://getdata-graph-digitizer.com)
> - Utilize a App criada pelo COMSOL de modo a facilitar a inserção das tabelas : [Tutorial](https://www.comsol.com/blogs/model-magnetic-materials-in-the-frequency-domain-with-an-app/) e [Calculadora](https://www.comsol.com/model/effective-nonlinear-magnetic-curves-calculator-30941)
> - Para os mais [interessados](https://media.giphy.com/media/a5viI92PAF89q/giphy.gif) no assunto sobre Curvas BH/HB: https://www.comsol.com/model/external-material-ac-dc-module-general-hb-bh-relation-32321 **e** https://www.comsol.com/model/comparison-of-effective-h-b-b-h-curve-with-linear-and-nonlinear-material-models-33981 
  
*4. Faça o estudo de 1/2 e 1/4 da geometria inicial. Compare os resultados. (Só será possível fazer os estudos caso haja simetria!)*
> *Tips*
> - https://www.comsol.com/support/knowledgebase/1038/
> - https://www.comsol.com/blogs/exploiting-symmetry-simplify-magnetic-field-modeling/
> - https://www.comsol.com/blogs/advanced-visualization-techniques-in-postprocessing/
> - https://cn.comsol.com/forum/thread/132711/how-to-simulate-only-a-quarter-part?last=2017-01-03T12:55:20Z
> - **Para ver o plot da geometria total é necessário usarem o "2D Sector". Tem-se que adicionar no separador "Data sets" tal como está no [video](https://www.comsol.com/video/modeling-rotating-electrical-machines-in-comsol-multiphysics) do primeiro TPC**


## Análise no Tempo

*5. Faça um estudo "Parametric" e outro "Time-Dependent" com a mesma geometria inicial (e as devidas modificações para fazer os respectivos estudos). Compare os resultados ( Tempo de estudos, divergências e resultado final).*     
 
_______________________
### Entrega da Tarefa

Envie por email ( para brunocfigueiredo@tecnico.ulisboa.pt ) um PDF com "prints" dos gráficos e as respectivas legendas *(por baixo das imagens no PDF)* a justificar, de forma resumida, os mesmos visando a questões correspondentes na tarefa proposta. 