
# Parallel Computing 
2020-1

[César Pedraza Bonilla](http://dis.unal.edu.co/~capedrazab/)


## Content

### Introducción

* Computación paralela. Generalidades [ppt](https://github.com/capedrazab/pc-20201/blob/master/introduccion_computacion_paralela.pptx)
* Modelos de paralelismo [pdf](https://github.com/capedrazab/pc-20201/blob/master/2-modelosParalelismo.pdf)
* Medición de rendimiento [pdf](https://github.com/capedrazab/pc-20201/blob/master/3-AnalisisRendimiento.pdf)
* Ley de Amdahl  
* Escalabilidad  

  Clase 17-03-2020 [video](https://drive.google.com/file/d/1xOE0aMZmpG_aoZWQ1a2byCEYEwNOio3O/view?usp=sharing) - [pdf](https://github.com/capedrazab/pc-20201/blob/master/PC_17032020.pdf)


### Paralelismo con arquitecturas de memoria compartida - OpenMP
* Generalidades  
* False sharing 
* Creación de hilos 
* Sincronización
* Anidamiento

  Diapositivas [pdf](https://github.com/capedrazab/pc-20201/blob/master/5-openMP.pdf)

  OpenMP Books [web](https://www.openmp.org/resources/openmp-books/)

  OpenMP Reference guides [web](https://www.openmp.org/resources/refguides/#)


  Clase 19-03-2020 OpenMP
[video](https://drive.google.com/open?id=1KNrtc887tsDnBBcQoy3sczqb9yttlsDj) - [pdf](https://github.com/capedrazab/pc-20201/blob/master/PC_19032020.pdf)

  Clase 24-03-2020 OpenMP
[video1](https://drive.google.com/file/d/1_sEQxPpKUKz7aOwn_4SJ4JuokU6cazWv/view?usp=sharing) -
[video2](https://drive.google.com/file/d/1y2uv-RL2mq6tAp3YBIGMLR3MXysygcVm/view?usp=sharing)
[pdf](https://github.com/capedrazab/pc-20201/blob/master/PC_24032020.pdf)

  Clase 26-03-2020 OpenMP
[video](https://drive.google.com/file/d/14qK_PkfPrEKjkLStkj4vK2yeYvGdZF3o/view?usp=sharing) -
[pdf](https://github.com/capedrazab/pc-20201/blob/master/PC_26032020.pdf)

  Clase 31-03-2020 OpenMP
[video](https://drive.google.com/file/d/1hd1BPwzXK0OU4vFVu2j_pNwiiH6pdJVD/view?usp=sharing) -
[pdf](https://github.com/capedrazab/pc-20201/blob/master/PC_31032020.pdf)

### Paralelismo con arquitecturas de memoria compartida - CUDA
* Introducción
* Jerarquía de Hilos
* Jerarquía de memoria
* Sincronización
* Consideraciones para rendimiento

  CUDA programming guide [web](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) - 
  Instalación de CUDA en Colab [web](https://github.com/capedrazab/pc-20201/blob/master/CUDA_Colab_install)

  Clase 16-04-2020 Introducción a CUDA
  [video](https://drive.google.com/file/d/1groDUqzRmidDaCCGFq72h2sP7aYlZE0y/view?usp=sharing)

  Clase 21-04-2020 Introducción a CUDA C
[video1](https://drive.google.com/file/d/1uprbM7DIEFA9cHgH78b6mfC1OeEETwCE/view?usp=sharing) 
[video2](https://drive.google.com/file/d/1xG52hRc0q-IvifjCT_REXtAPU8D1iOw0/view?usp=sharing) 
[pdf](https://github.com/capedrazab/pc-20201/blob/master/PC_21042020.pdf) 

  Clase 28-04-2020 Introducción a CUDA C
[video1](https://drive.google.com/file/d/1a46BRp0wBW7tSk5cJz_oANOZ1RwRptEw/view?usp=sharing) 

  Clase 30-04-2020 Introducción a CUDA C 
[video](https://drive.google.com/file/d/1ExlYOitpx4wzZEZjyrfjWDjeghZFVvKZ/view?usp=sharing)

  Clase 05-05-2020 CUDA C 
  [video](https://drive.google.com/file/d/1ZIsfNWkzjylJ4jwZ0RaqCvMhZpPjrNKh/view?usp=sharing)

    * CUDA occupancy calculator [xls](https://github.com/capedrazab/pc-20201/blob/master/CUDA_Occupancy_Calculator.xls)
    * CUDA pi [src](https://github.com/capedrazab/pc-20201/blob/master/pi.cu)

  Clase 12-05-2020 NV profiler [video](https://drive.google.com/file/d/1ARKPyHfMyQUa5ntqEOCzDt4fPmmtOKRc/view?usp=sharing)

### Paralelismo con arquitecturas de memoria distribuida - MPI
* Clusters
* Generalidades
* Librería MPI
* Aplicaciones 

  Clase 26-05-2020 MPI Introducción [video](https://drive.google.com/file/d/1x4B-DNbNUWXUU4yTEqWeIjC9zw_fz7Dj/view?usp=sharing)


  Clase 28-05-2020 MPI Introducción [video](https://drive.google.com/file/d/1fLVcCuAK-7k4c8-LHgpGUmqjYMKqAEOn/view?usp=sharing)

  mpi_test [src](https://github.com/capedrazab/pc-20201/blob/master/mpi_test.c)	

  mpi_bcast [src](https://github.com/capedrazab/pc-20201/blob/master/mpi_bcast-test.c)	

  mpi_gather [src](https://github.com/capedrazab/pc-20201/blob/master/mpi_gather-test.c)	

  mpi_scatter [src](https://github.com/capedrazab/pc-20201/blob/master/mpi_scatter-test.c)	

  Diapositivas [pdf](https://github.com/capedrazab/pc-20201/blob/master/6-MPI.pdf)

## Bibliografía
* Programming massively parallel processos, Kirk David, Hwu Wen-Mei. Editorial Morgan Kaufmann. 2010.
* CUDA by example. Sanders Jason, Kandrot Edward. Editorial Addison Wesley. 2011.
* Parallel Programming. Rauber Thomas, Rnger Gudula. Editorial Springer. 2010.

##Otros
* Instrucciones para instalar kernel de c para jupyter [text](https://github.com/capedrazab/pc-20201/blob/master/jupyter_ckernel_docker_install) (previamente instalar jupyter)
* Notebook de paralelización con hilos POSIX - pi [ipynb](https://github.com/capedrazab/pc-20201/blob/master/threads_posix.ipynb)  
* Notebook de paralelización con OpenMP - pi [ipynb](https://github.com/capedrazab/pc-20201/blob/master/openMP.ipynb)
* Instrucciones para instalar openMPI [text](https://github.com/capedrazab/pc-20201/blob/master/MPI_configurar-cluster-cloud.txt) 

##Prácticas

* Práctica 1 [pdf](https://github.com/capedrazab/pc-20201/blob/master/practica1.pdf) 14 Abril 2020
* Práctica 2 [pdf](https://github.com/capedrazab/pc-20201/blob/master/practica2.pdf) 21 abril 2020
* Práctica 3 CUDA variando número de bloques e hilos 19 mayo 2020

## Evaluación

* Parcial 1 30%
* Parcial 2 30%
* Prácticas 40%
