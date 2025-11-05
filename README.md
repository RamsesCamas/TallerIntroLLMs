# 🚀 Domina los Bloques de ChatGPT - Taller Completo

Un taller educativo progresivo de 3 horas que te lleva desde conceptos básicos de NLP hasta la implementación de un GPT simplificado desde cero con PyTorch.

> **💡 Optimizado para Google Colab:** Este taller está diseñado para ejecutarse en Google Colab (o cualquier entorno de notebooks en la nube) para evitar completamente problemas con dependencias locales. ¡Solo sube los notebooks y ejecuta! 🚀

## 📋 Descripción

Este taller está diseñado para estudiantes con conocimientos básicos de programación pero poca o ninguna experiencia en NLP o Deep Learning. A través de 6 notebooks de Jupyter cuidadosamente estructurados, aprenderás los fundamentos que sustentan modelos como ChatGPT.

**✨ Ventaja clave:** No necesitas instalar nada localmente. Todo funciona directamente en tu navegador con acceso a GPU gratuita.

## 🎯 Objetivos del Taller

Al completar este taller, serás capaz de:

- ✅ Entender cómo funcionan los modelos de lenguaje desde lo básico (bigramas) hasta transformers
- ✅ Implementar tokenizadores robustos
- ✅ Usar herramientas profesionales de NLP (NLTK, Spacy)
- ✅ Construir y entrenar redes neuronales con PyTorch
- ✅ Implementar un GPT simplificado desde cero
- ✅ Generar texto al estilo de Cervantes con tu propio modelo
- ✅ Comprender la arquitectura transformer y self-attention

## 📚 Estructura del Taller

### Notebook 1: Bigramas - Fundamentos de Modelado de Lenguaje
**Tiempo estimado:** 20 minutos

Aprende los conceptos fundamentales:
- Qué es un modelo de lenguaje estadístico
- Probabilidades condicionales P(palabra₂|palabra₁)
- Generación de texto simple
- Limitaciones de modelos n-grama

**Key takeaways:** Predicción probabilística, vocabulario, limitaciones de contexto

---

### Notebook 2: Tokenización con Regex
**Tiempo estimado:** 25 minutos

Domina la tokenización:
- Tokenización básica vs regex vs profesional
- Crear vocabularios (word2idx, idx2word)
- Funciones encode() y decode()
- Casos especiales del español (acentos, puntuación)

**Key takeaways:** Tokenización es crucial, vocabulario limpio, mapeos bidireccionales

---

### Notebook 3: NLTK - Herramientas Profesionales
**Tiempo estimado:** 30 minutos

Explora herramientas clásicas de NLP:
- word_tokenize() y sent_tokenize()
- Stopwords en español
- Part-of-Speech tagging (inglés)
- Pipeline de preprocesamiento
- Análisis de frecuencias y Ley de Zipf

**Key takeaways:** NLP clásico, stopwords, estadística de texto

---

### Notebook 4: Spacy - NLP Moderno
**Tiempo estimado:** 35 minutos

Usa NLP de última generación:
- Named Entity Recognition (NER)
- Dependency parsing con visualización
- Lematización avanzada en español
- Extracción de relaciones sujeto-verbo-objeto
- Introducción a word embeddings (conceptual)

**Key takeaways:** NLP moderno, parsing sintáctico, embeddings

---

### Notebook 5: Redes Neuronales con PyTorch - Dataset Iris
**Tiempo estimado:** 35 minutos

Fundamentos de Deep Learning:
- Arquitectura de redes neuronales
- Forward pass, loss, backpropagation
- Implementación en PyTorch desde cero
- Training loop completo
- Evaluación con métricas y visualizaciones
- Experimentación con hiperparámetros

**Key takeaways:** PyTorch, backprop, optimización, evaluación

---

### Notebook 6: GPT desde Cero - El Quijote ⭐
**Tiempo estimado:** 55 minutos

La culminación del taller:
- Arquitectura transformer completa
- Self-attention desde cero
- Multi-head attention
- Positional embeddings
- Entrenamiento con el Quijote en español
- Generación de texto autoregresiva
- Análisis de matrices de atención
- Comparación con ChatGPT/GPT-4

**Key takeaways:** Transformers, self-attention, generación de texto, ¡entender GPT!

---

## 🛠️ Requisitos Previos

### Conocimientos:
- Python básico (funciones, clases, listas)
- Programación orientada a objetos (básica)
- Álgebra lineal básica (matrices, vectores) - útil pero no esencial

### No necesitas experiencia en:
- NLP o procesamiento de texto
- Machine Learning o Deep Learning
- PyTorch u otros frameworks

## 🚀 Configuración e Instalación

### 🎯 Opción Recomendada: Google Colab o Entorno de Notebooks

**Este taller está diseñado específicamente para ejecutarse en Google Colab o cualquier entorno de notebooks en la nube** (Kaggle, Paperspace, etc.) para evitar problemas con dependencias locales.

#### Google Colab (Recomendado) ⭐

La forma más fácil y sin complicaciones:

1. Ve a [Google Colab](https://colab.research.google.com/)
2. Sube cada notebook (.ipynb) usando "Archivo → Subir notebook"
3. ¡Ejecuta! Las dependencias se instalan automáticamente en cada notebook

**Ventajas:**
- ✅ **GPU T4 gratis** - Entrenamiento rápido del modelo GPT
- ✅ **Cero configuración** - Todo pre-instalado (PyTorch, NumPy, etc.)
- ✅ **Sin conflictos de dependencias** - Entorno aislado por notebook
- ✅ **Acceso desde cualquier lugar** - Solo necesitas un navegador
- ✅ **No consume espacio local** - Los datos están en la nube

#### Otras Opciones de Notebooks en la Nube:

- **Kaggle Notebooks**: Similar a Colab, también incluye GPU gratis
- **Paperspace Gradient**: Opciones gratuitas disponibles
- **Binder**: Sin GPU pero funciona para notebooks 1-4

---

### ⚠️ Instalación Local (NO Recomendada)

**Nota importante:** La instalación local puede generar conflictos de dependencias, especialmente con PyTorch, CUDA, Spacy y NLTK. **Solo sigue estos pasos si tienes experiencia configurando entornos de Python.**

<details>
<summary>Click para ver instrucciones de instalación local (avanzado)</summary>

#### 1. Clonar o descargar el repositorio

```bash
git clone <repository-url>
cd IntroLLMs
```

#### 2. Crear entorno virtual (obligatorio)

```bash
# Con conda (recomendado)
conda create -n intro-llms python=3.9
conda activate intro-llms

# O con venv
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

#### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

#### 4. Descargar recursos de NLTK

```python
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('averaged_perceptron_tagger')"
```

#### 5. Descargar modelo de Spacy

```bash
python -m spacy download es_core_news_sm
```

#### 6. Iniciar Jupyter

```bash
jupyter notebook
```

**Problemas Comunes en Instalación Local:**
- PyTorch con CUDA requiere drivers NVIDIA actualizados
- Conflictos entre versiones de NumPy y PyTorch
- Spacy puede fallar si no hay compilador C++ instalado
- NLTK requiere permisos para descargar corpus

**Por eso recomendamos Google Colab 😊**

</details>

## 📖 Orden de Ejecución

Sigue el orden numérico de los notebooks:

1. `01_bigramas_introduccion.ipynb`
2. `02_tokenizacion_regex.ipynb`
3. `03_nltk_tokenizacion.ipynb`
4. `04_spacy_nlp_avanzado.ipynb`
5. `05_ann_pytorch_iris.ipynb`
6. `06_gpt_desde_cero_quijote.ipynb`

**⚠️ Importante:** Cada notebook asume que has completado los anteriores. Los conceptos se construyen progresivamente.

## ⏱️ Tiempo Estimado por Sección

| Notebook | Contenido | Tiempo |
|----------|-----------|--------|
| 1 | Bigramas | 20 min |
| 2 | Tokenización | 25 min |
| 3 | NLTK | 30 min |
| 4 | Spacy | 35 min |
| 5 | PyTorch + Iris | 35 min |
| 6 | GPT desde cero | 55 min |
| **Total** | | **3 horas** |

*Nota: Tiempos incluyen lectura, ejecución y experimentación básica.*

## 💡 Consejos para Aprovechar el Taller

### Durante el Taller:

1. **Lee los comentarios**: Cada línea de código tiene explicaciones detalladas
2. **Ejecuta celda por celda**: No ejecutes todo de golpe; entiende cada paso
3. **Experimenta**: Cada notebook tiene una sección "🧪 Experimenta" - úsala
4. **Toma notas**: Hay muchos conceptos nuevos
5. **No te saltes notebooks**: La progresión es intencional

### Después del Taller:

1. **Revisa los notebooks**: Repasa los conceptos que no quedaron claros
2. **Haz los desafíos extras**: Cada notebook tiene ejercicios opcionales
3. **Modifica hiperparámetros**: Especialmente en notebooks 5 y 6
4. **Entrena con tus datos**: Usa otros textos en español
5. **Comparte tus resultados**: Genera texto creativo y compártelo

## 🎓 Conceptos Clave por Notebook

### Notebook 1:
- Modelo de lenguaje, bigramas, probabilidad condicional

### Notebook 2:
- Tokenización, regex, vocabulario, encode/decode

### Notebook 3:
- NLTK, stopwords, POS tagging, Ley de Zipf

### Notebook 4:
- Spacy, NER, dependency parsing, lematización

### Notebook 5:
- Red neuronal, PyTorch, forward/backward pass, loss, optimización

### Notebook 6:
- Transformer, self-attention, multi-head attention, embeddings, generación autoregresiva

## 🔍 Troubleshooting

### 💡 Problemas en Google Colab (la mayoría se resuelven solos)

#### Problema: Error al instalar dependencias
**Solución:** Cada notebook instala sus propias dependencias automáticamente. Simplemente reinicia el runtime:
- `Runtime → Restart runtime` y ejecuta las celdas nuevamente

#### Problema: CUDA out of memory (Notebook 6)
**Solución:** Reduce los hiperparámetros en el notebook:
```python
batch_size = 32      # En lugar de 64
n_embd = 256         # En lugar de 384
n_layer = 4          # En lugar de 6
```

#### Problema: Desconexión por inactividad
**Solución:** Google Colab desconecta después de ~30 min de inactividad. Para evitarlo:
- Mantén la pestaña activa durante el entrenamiento (Notebook 6)
- O re-ejecuta el notebook (los datos se descargan automáticamente)

#### Problema: GPU no disponible
**Solución:** Activa la GPU:
1. `Runtime → Change runtime type`
2. Selecciona `T4 GPU` o `GPU`
3. Click `Save`

---

### ⚙️ Problemas en Instalación Local (si decidiste no usar Colab)

#### Problema: "No module named 'X'"
**Solución:** Verifica que tu entorno virtual esté activado e instala:
```bash
pip install X
```

#### Problema: Modelo de Spacy no encontrado
**Solución:**
```bash
python -m spacy download es_core_news_sm
```

#### Problema: NLTK corpus no encontrado
**Solución:**
```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

#### Problema: PyTorch no detecta GPU
**Solución:** Reinstala PyTorch con soporte CUDA:
```bash
# Visita https://pytorch.org/get-started/locally/
# y usa el comando apropiado para tu sistema
```

---

### 📝 Problemas de Contenido

#### Problema: El entrenamiento es muy lento (Notebook 6)
**Solución:**
- **Usa Google Colab con GPU T4** (10-15 min) en lugar de CPU (45-60 min)
- Reduce `max_iters` a 2000 para pruebas rápidas (~3-5 min)

#### Problema: Generación de texto incoherente (Notebook 6)
**Solución:** Esto es normal con pocos datos y poco entrenamiento. Para mejorar:
- El modelo necesita más entrenamiento: `max_iters = 10000` (~30 min)
- O modelo más grande: `n_layer = 8`, `n_embd = 512`
- O usa temperatura más baja para generación: `temperature = 0.7`

#### Problema: No entiendo un concepto
**Solución:**
- Revisa los notebooks anteriores (los conceptos son progresivos)
- Lee la sección "💡 INTERPRETACIÓN" en cada celda
- Consulta los recursos adicionales al final del README

## 📊 Recursos de Hardware

### Mínimo:
- CPU: Cualquier procesador moderno
- RAM: 4GB
- Almacenamiento: 500MB

### Recomendado:
- GPU: T4 (Google Colab Free Tier)
- RAM: 8GB
- Almacenamiento: 1GB

### Tiempos de Entrenamiento (Notebook 6):
- GPU T4 (Colab): ~10-15 minutos
- CPU moderno: ~45-60 minutos

## 📚 Recursos Adicionales

### Para Profundizar:

**Cursos:**
- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) - Andrej Karpathy
- [Fast.ai - Practical Deep Learning](https://course.fast.ai/)
- [CS224N - NLP with Deep Learning (Stanford)](http://web.stanford.edu/class/cs224n/)

**Papers:**
- [Attention is All You Need](https://arxiv.org/abs/1706.03762) - Paper original de Transformers
- [Language Models are Unsupervised Multitask Learners](https://d4mucfpksywv.cloudfront.net/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) - GPT-2

**Visualizaciones:**
- [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/)
- [The Illustrated GPT-2](http://jalammar.github.io/illustrated-gpt2/)

**Libros:**
- "Speech and Language Processing" - Jurafsky & Martin
- "Deep Learning" - Goodfellow, Bengio & Courville

## 🤝 Contribuciones

Este material es educativo y de código abierto. Contribuciones son bienvenidas:

- Reporta bugs o errores
- Sugiere mejoras pedagógicas
- Agrega ejercicios adicionales
- Traduce a otros idiomas
- Mejora documentación

## 📄 Licencia

Este proyecto está bajo licencia MIT. Siéntete libre de usar, modificar y distribuir con atribución.

## 👨‍🏫 Sobre el Taller

Creado para estudiantes que quieren entender cómo funcionan los modelos de lenguaje grandes (LLMs) como ChatGPT, pero partiendo desde cero. El énfasis está en la comprensión conceptual y la implementación paso a paso.

**Filosofía del taller:**
- Claridad pedagógica > eficiencia de código
- Entender cada línea > ejecutar código mágico
- Progresión gradual > saltos conceptuales
- Hands-on > teoría pura

## 🎉 Créditos

- Código base de GPT: [Andrej Karpathy's nanoGPT](https://github.com/karpathy/nanoGPT)
- Dataset: Don Quijote de [Project Gutenberg](https://www.gutenberg.org/)
- Iris dataset: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/iris)

## 📧 Contacto

Para preguntas, sugerencias o feedback sobre el taller, por favor abre un issue en el repositorio.

---

**¡Disfruta el taller y bienvenido al mundo de los LLMs!** 🚀

*"En un lugar de La Mancha, de cuyo nombre no quiero acordarme..."* - Miguel de Cervantes
