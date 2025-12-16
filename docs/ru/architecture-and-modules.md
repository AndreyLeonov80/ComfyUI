# Архитектура ComfyUI и Разработка Модулей

## Содержание

1. [Обзор Архитектуры](#обзор-архитектуры)
2. [Ключевые Компоненты](#ключевые-компоненты)
3. [Система Узлов (Nodes)](#система-узлов-nodes)
4. [Система Выполнения](#система-выполнения)
5. [Разработка Пользовательских Узлов](#разработка-пользовательских-узлов)
6. [Расширение ComfyUI](#расширение-comfyui)
7. [Примеры и Лучшие Практики](#примеры-и-лучшие-практики)

---

## Обзор Архитектуры

ComfyUI представляет собой мощный и модульный визуальный AI-движок, построенный на основе **графовой/узловой архитектуры**. Система позволяет создавать и выполнять сложные пайплайны генерации изображений без необходимости писать код.

### Основные Принципы Архитектуры

1. **Узловая Система (Node-Based System)**: Вся функциональность представлена в виде узлов (nodes), которые можно соединять для создания рабочих процессов (workflows).

2. **Модульность**: Каждый узел инкапсулирует определённую функциональность и может быть легко заменён или расширен.

3. **Асинхронное Выполнение**: Система использует асинхронную очередь для выполнения задач, что позволяет эффективно обрабатывать несколько запросов.

4. **Умное Кэширование**: ComfyUI кэширует результаты узлов и повторно выполняет только изменённые части графа.

5. **Управление Памятью**: Интеллектуальная система управления памятью с автоматической выгрузкой моделей для работы даже на GPU с 1GB VRAM.

### Архитектурная Диаграмма

```
┌─────────────────────────────────────────────────────────────┐
│                    ComfyUI Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐      ┌──────────────┐    ┌──────────────┐ │
│  │   Frontend  │◄────►│    Server    │◄──►│   Execution  │ │
│  │  (Web UI)   │      │  (server.py) │    │(execution.py)│ │
│  └─────────────┘      └──────────────┘    └──────────────┘ │
│         │                     │                    │         │
│         │                     │                    │         │
│         ▼                     ▼                    ▼         │
│  ┌─────────────┐      ┌──────────────┐    ┌──────────────┐ │
│  │   WebSocket │      │     API      │    │  Node Graph  │ │
│  │   Events    │      │   Routes     │    │   Validator  │ │
│  └─────────────┘      └──────────────┘    └──────────────┘ │
│                               │                    │         │
│                               ▼                    ▼         │
│                       ┌──────────────┐    ┌──────────────┐ │
│                       │    Nodes     │◄──►│    Cache     │ │
│                       │  (nodes.py)  │    │   System     │ │
│                       └──────────────┘    └──────────────┘ │
│                               │                              │
│         ┌─────────────────────┼─────────────────────┐       │
│         │                     │                     │       │
│         ▼                     ▼                     ▼       │
│  ┌────────────┐      ┌──────────────┐      ┌────────────┐ │
│  │   Model    │      │   Sampling   │      │   Image    │ │
│  │ Management │      │   (comfy/)   │      │ Processing │ │
│  └────────────┘      └──────────────┘      └────────────┘ │
│         │                     │                     │       │
│         └─────────────────────┴─────────────────────┘       │
│                               │                              │
│                               ▼                              │
│                       ┌──────────────┐                       │
│                       │   PyTorch    │                       │
│                       │   Backend    │                       │
│                       └──────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Ключевые Компоненты

### 1. **main.py** - Точка Входа

Главный файл приложения, который:
- Инициализирует логирование
- Загружает конфигурацию
- Применяет пользовательские пути для моделей
- Запускает веб-сервер
- Инициализирует систему узлов

### 2. **server.py** - Веб-Сервер

Реализует HTTP и WebSocket сервер на основе `aiohttp`:

```python
# Основные возможности:
- HTTP API endpoints для управления workflow
- WebSocket для real-time коммуникации с клиентом
- Управление очередью выполнения
- Загрузка и сохранение workflows
- Обслуживание статических файлов фронтенда
```

**Ключевые Endpoints:**
- `POST /prompt` - Отправка workflow на выполнение
- `GET /history` - Получение истории выполнения
- `GET /queue` - Получение текущей очереди
- `WS /ws` - WebSocket соединение для событий

### 3. **nodes.py** - Реестр Узлов

Центральный регистр всех доступных узлов в системе:

```python
# Глобальные словари
NODE_CLASS_MAPPINGS = {}  # Мапинг имя узла -> класс узла
NODE_DISPLAY_NAME_MAPPINGS = {}  # Мапинг имя узла -> отображаемое имя
```

**Основные функции:**
- `init_extra_nodes()` - Инициализация встроенных узлов
- `init_external_custom_nodes()` - Загрузка пользовательских узлов
- `load_custom_node()` - Загрузка отдельного модуля узлов

### 4. **execution.py** - Система Выполнения

Управляет выполнением графа узлов:

**Ключевые Классы:**

```python
class PromptExecutor:
    """Выполняет граф узлов"""
    - Валидирует входные данные
    - Определяет порядок выполнения
    - Управляет кэшированием
    - Обрабатывает ошибки

class ExecutionList:
    """Управляет списком узлов для выполнения"""
    
class DynamicPrompt:
    """Представляет динамический prompt с возможностью изменения"""
```

**Система Кэширования:**
- `BasicCache` - Базовое кэширование
- `LRUCache` - Кэш с вытеснением по давности использования
- `RAMPressureCache` - Кэш, учитывающий давление на память
- `HierarchicalCache` - Иерархическое кэширование

### 5. **comfy/** - Основная Библиотека

Содержит всю логику работы с моделями машинного обучения:

```
comfy/
├── sd.py                    # Stable Diffusion модели
├── model_management.py      # Управление памятью и моделями
├── model_patcher.py         # Динамическое изменение моделей
├── samplers.py              # Алгоритмы сэмплирования
├── controlnet.py            # ControlNet поддержка
├── clip_model.py            # CLIP модели
├── clip_vision.py           # CLIP Vision
├── lora.py                  # LoRA поддержка
├── k_diffusion/             # K-diffusion сэмплеры
└── ldm/                     # Latent Diffusion Models
```

**Ключевые Модули:**

#### model_management.py
Управляет GPU памятью и загрузкой моделей:

```python
- load_model_gpu() - Загрузка модели в GPU
- unload_model() - Выгрузка модели
- soft_empty_cache() - Мягкая очистка кэша
- get_free_memory() - Получение доступной памяти
```

#### sd.py
Загрузка и управление Stable Diffusion моделями:

```python
- load_checkpoint() - Загрузка checkpoint
- load_lora_for_models() - Применение LoRA
- VAE(), CLIP() - Классы для компонентов модели
```

#### samplers.py
Реализует различные алгоритмы сэмплирования:

```python
- sample() - Основная функция сэмплирования
- KSampler - Класс для настройки сэмплера
- Различные scheduler'ы (normal, karras, exponential, etc.)
```

### 6. **folder_paths.py** - Управление Путями

Управляет путями к моделям и ресурсам:

```python
# Основные функции
- get_folder_paths(folder_name) - Получить пути для типа ресурса
- get_filename_list(folder_name) - Список файлов в категории
- add_model_folder_path() - Добавить путь для моделей
```

**Поддерживаемые Категории:**
- checkpoints
- vae
- loras
- clip
- controlnet
- upscale_models
- embeddings
- hypernetworks
- и другие...

### 7. **custom_nodes/** - Пользовательские Узлы

Директория для пользовательских расширений:

```
custom_nodes/
├── your_custom_node/
│   ├── __init__.py
│   ├── nodes.py
│   └── pyproject.toml (опционально)
└── another_node.py
```

---

## Система Узлов (Nodes)

### Анатомия Узла

Узел в ComfyUI - это Python класс с определённой структурой:

#### Версия 1 (Классическая)

```python
class MyNode:
    """
    Классический узел ComfyUI
    """
    
    @classmethod
    def INPUT_TYPES(cls):
        """
        Определяет входные параметры узла
        
        Returns:
            dict: Словарь с required и optional входами
        """
        return {
            "required": {
                "image": ("IMAGE",),  # Обязательный вход
                "strength": ("FLOAT", {
                    "default": 1.0,
                    "min": 0.0,
                    "max": 2.0,
                    "step": 0.01
                }),
            },
            "optional": {
                "mask": ("MASK",),  # Опциональный вход
            }
        }
    
    RETURN_TYPES = ("IMAGE",)  # Типы возвращаемых значений
    RETURN_NAMES = ("processed_image",)  # Имена выходов (опционально)
    FUNCTION = "process"  # Имя метода для выполнения
    CATEGORY = "image/processing"  # Категория в меню
    
    def process(self, image, strength, mask=None):
        """
        Основная логика узла
        
        Args:
            image: Входное изображение
            strength: Сила эффекта
            mask: Опциональная маска
            
        Returns:
            tuple: Кортеж с результатами (должен соответствовать RETURN_TYPES)
        """
        # Ваша логика обработки
        processed = image * strength
        
        if mask is not None:
            processed = processed * mask
        
        return (processed,)  # Всегда возвращаем кортеж!

# Регистрация узла
NODE_CLASS_MAPPINGS = {
    "MyCustomNode": MyNode
}

NODE_DISPLAY_NAME_MAPPINGS = {
    "MyCustomNode": "My Custom Node 🎨"
}
```

#### Версия 3 (Современная API)

```python
from comfy_api.latest import ComfyExtension, io

class MyModernNode(io.ComfyNode):
    """
    Современный узел с использованием новой API
    """
    
    @classmethod
    def define_schema(cls) -> io.Schema:
        """
        Определяет схему узла
        """
        return io.Schema(
            node_id="MyModernNode",
            display_name="My Modern Node",
            category="image/processing",
            description="Обрабатывает изображение с заданной силой",
            inputs=[
                io.Image.Input("image", tooltip="Входное изображение"),
                io.Float.Input(
                    "strength",
                    default=1.0,
                    min=0.0,
                    max=2.0,
                    step=0.01,
                    display_mode=io.NumberDisplay.slider
                ),
                io.Mask.Input("mask", optional=True, tooltip="Опциональная маска"),
            ],
            outputs=[
                io.Image.Output(name="processed_image"),
            ],
        )
    
    @classmethod
    def execute(cls, image, strength, mask=None) -> io.NodeOutput:
        """
        Выполнение узла
        """
        processed = image * strength
        
        if mask is not None:
            processed = processed * mask
        
        return io.NodeOutput(processed)

# Создание расширения
class MyExtension(ComfyExtension):
    async def get_node_list(self) -> list[type[io.ComfyNode]]:
        return [MyModernNode]

# Точка входа для ComfyUI
async def comfy_entrypoint() -> MyExtension:
    return MyExtension()
```

### Типы Данных Узлов

ComfyUI поддерживает следующие основные типы:

#### Базовые Типы

```python
"INT"        # Целое число
"FLOAT"      # Число с плавающей точкой
"STRING"     # Строка
"BOOLEAN"    # Булево значение
```

#### Типы ML Моделей

```python
"MODEL"      # Модель диффузии (UNet)
"VAE"        # Variational Autoencoder
"CLIP"       # CLIP текстовый энкодер
"CONDITIONING"  # Conditioning (embeddings)
```

#### Типы Данных

```python
"IMAGE"      # Изображения [B, H, W, C] в формате float32 (0-1)
"MASK"       # Маски [B, H, W] в формате float32 (0-1)
"LATENT"     # Латентные представления {"samples": tensor}
```

#### Специальные Типы

```python
"CONTROL_NET"     # ControlNet модель
"UPSCALE_MODEL"   # Модель апскейла
"STYLE_MODEL"     # Style модель
"GLIGEN"          # GLIGEN модель
```

### Расширенные Возможности Узлов

#### Ленивая Оценка (Lazy Evaluation)

```python
class LazyNode(io.ComfyNode):
    @classmethod
    def define_schema(cls) -> io.Schema:
        return io.Schema(
            node_id="LazyNode",
            inputs=[
                io.String.Input("mode"),
                io.Image.Input("image1", lazy=True),  # Вычисляется только при необходимости
                io.Image.Input("image2", lazy=True),
            ],
            outputs=[io.Image.Output()],
        )
    
    @classmethod
    def check_lazy_status(cls, mode, image1, image2):
        """
        Определяет, какие ленивые входы нужно вычислить
        
        Args:
            mode: Уже вычисленные значения
            image1, image2: None если ещё не вычислены
            
        Returns:
            list: Список имён входов для вычисления
        """
        if mode == "use_first":
            return ["image1"]
        elif mode == "use_second":
            return ["image2"]
        else:
            return []
    
    @classmethod
    def execute(cls, mode, image1=None, image2=None):
        if mode == "use_first":
            return io.NodeOutput(image1)
        elif mode == "use_second":
            return io.NodeOutput(image2)
        return io.NodeOutput(None)
```

#### IS_CHANGED / fingerprint_inputs

Контроль повторного выполнения узла:

```python
# Версия 1
class LoadImageNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {"required": {"image_path": ("STRING", {})}}
    
    RETURN_TYPES = ("IMAGE",)
    FUNCTION = "load_image"
    
    @classmethod
    def IS_CHANGED(cls, image_path):
        """
        Возвращает уникальное значение, если входы изменились
        """
        import hashlib
        import os
        
        if os.path.exists(image_path):
            # Возвращаем хэш файла
            with open(image_path, 'rb') as f:
                return hashlib.md5(f.read()).hexdigest()
        return ""
    
    def load_image(self, image_path):
        # Логика загрузки изображения
        pass

# Версия 3
class LoadImageModern(io.ComfyNode):
    @classmethod
    def fingerprint_inputs(cls, image_path):
        """
        Аналог IS_CHANGED для новой API
        """
        import hashlib
        if os.path.exists(image_path):
            with open(image_path, 'rb') as f:
                return hashlib.md5(f.read()).hexdigest()
        return ""
```

#### VALIDATE_INPUTS

Валидация входных данных перед выполнением:

```python
class ValidatingNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "width": ("INT", {"min": 64, "max": 4096}),
                "height": ("INT", {"min": 64, "max": 4096}),
            }
        }
    
    @classmethod
    def VALIDATE_INPUTS(cls, width, height):
        """
        Валидация входов
        
        Returns:
            True если валидация прошла успешно
            str с сообщением об ошибке если не прошла
        """
        if width % 8 != 0:
            return "Width must be divisible by 8"
        if height % 8 != 0:
            return "Height must be divisible by 8"
        if width * height > 4096 * 4096:
            return "Total resolution is too large"
        return True
```

---

## Система Выполнения

### Жизненный Цикл Workflow

```
1. Отправка Workflow
   ↓
2. Валидация Графа
   ↓
3. Определение Порядка Выполнения
   ↓
4. Проверка Кэша
   ↓
5. Выполнение Узлов (по порядку)
   ↓
6. Кэширование Результатов
   ↓
7. Отправка Результата Клиенту
```

### Формат Workflow

Workflow представляет собой JSON с описанием графа:

```json
{
  "1": {
    "class_type": "CheckpointLoaderSimple",
    "inputs": {
      "ckpt_name": "sd_xl_base_1.0.safetensors"
    }
  },
  "2": {
    "class_type": "CLIPTextEncode",
    "inputs": {
      "text": "beautiful landscape",
      "clip": ["1", 1]
    }
  },
  "3": {
    "class_type": "KSampler",
    "inputs": {
      "seed": 42,
      "steps": 20,
      "cfg": 7.0,
      "sampler_name": "euler",
      "scheduler": "normal",
      "model": ["1", 0],
      "positive": ["2", 0],
      "negative": ["negative_prompt_node", 0],
      "latent_image": ["empty_latent", 0]
    }
  }
}
```

**Формат Ссылок:**
- `["node_id", output_index]` - ссылка на выход другого узла
- Узлы выполняются в порядке зависимостей

### Кэширование и Оптимизация

ComfyUI кэширует результаты узлов и повторно выполняет только изменённые части:

```python
# Пример: изменение только prompt'а
# Первое выполнение:
[LoadModel] → [EncodePrompt] → [Sample] → [Decode] → [Save]
   ✓            ✓                ✓          ✓         ✓

# Второе выполнение (изменён только prompt):
[LoadModel] → [EncodePrompt] → [Sample] → [Decode] → [Save]
   (cache)       ✓                ✓          ✓         ✓
```

**Типы Кэша:**

```python
# В main.py или через аргументы командной строки:

# Классический - выгружает всё ASAP
--cache-type classic

# LRU - хранит N последних результатов
--cache-type lru --lru-cache-size 10

# RAM Pressure - учитывает доступную память
--cache-type ram-pressure

# Без кэша
--cache-type none
```

---

## Разработка Пользовательских Узлов

### Структура Проекта Custom Node

#### Вариант 1: Простой Узел (один файл)

```
custom_nodes/
└── my_awesome_node.py
```

```python
# my_awesome_node.py

class MyAwesomeNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {"required": {"image": ("IMAGE",)}}
    
    RETURN_TYPES = ("IMAGE",)
    FUNCTION = "process"
    CATEGORY = "awesome"
    
    def process(self, image):
        return (image * 0.5,)

NODE_CLASS_MAPPINGS = {
    "MyAwesomeNode": MyAwesomeNode
}
```

#### Вариант 2: Пакет с Множеством Узлов

```
custom_nodes/
└── my_nodes_pack/
    ├── __init__.py
    ├── nodes.py
    ├── utils.py
    ├── pyproject.toml
    ├── requirements.txt
    └── web/
        └── js/
            └── my_nodes.js
```

```python
# __init__.py

from .nodes import NODE_CLASS_MAPPINGS, NODE_DISPLAY_NAME_MAPPINGS

__all__ = ['NODE_CLASS_MAPPINGS', 'NODE_DISPLAY_NAME_MAPPINGS']

# Опционально: веб-директория
WEB_DIRECTORY = "./web"
```

```python
# nodes.py

from .utils import my_helper_function

class NodeA:
    @classmethod
    def INPUT_TYPES(cls):
        return {"required": {"x": ("FLOAT",)}}
    
    RETURN_TYPES = ("FLOAT",)
    FUNCTION = "execute"
    CATEGORY = "my_pack"
    
    def execute(self, x):
        return (my_helper_function(x),)

class NodeB:
    # ... определение второго узла
    pass

NODE_CLASS_MAPPINGS = {
    "MyPackNodeA": NodeA,
    "MyPackNodeB": NodeB,
}

NODE_DISPLAY_NAME_MAPPINGS = {
    "MyPackNodeA": "Node A 🅰️",
    "MyPackNodeB": "Node B 🅱️",
}
```

```toml
# pyproject.toml

[project]
name = "my-nodes-pack"
version = "1.0.0"
description = "Awesome nodes for ComfyUI"
requires-python = ">=3.10"
dependencies = [
    "numpy",
    "pillow",
]

[tool.comfy]
# Автоматическая регистрация веб-директории
web = "web"
```

#### Вариант 3: Современный V3 Extension

```python
# __init__.py

from typing_extensions import override
from comfy_api.latest import ComfyExtension, io

class MyNodeA(io.ComfyNode):
    @classmethod
    def define_schema(cls) -> io.Schema:
        return io.Schema(
            node_id="MyPackNodeA",
            display_name="Node A",
            category="my_pack",
            inputs=[io.Float.Input("x")],
            outputs=[io.Float.Output()],
        )
    
    @classmethod
    def execute(cls, x) -> io.NodeOutput:
        return io.NodeOutput(x * 2)

class MyExtension(ComfyExtension):
    @override
    async def get_node_list(self) -> list[type[io.ComfyNode]]:
        return [MyNodeA]

async def comfy_entrypoint() -> MyExtension:
    return MyExtension()
```

### Работа с Изображениями

```python
import torch
import numpy as np
from PIL import Image

class ImageProcessorNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "image": ("IMAGE",),
            }
        }
    
    RETURN_TYPES = ("IMAGE",)
    FUNCTION = "process"
    CATEGORY = "image"
    
    def process(self, image):
        """
        image: torch.Tensor с формой [B, H, W, C]
               Значения в диапазоне [0, 1], dtype=float32
               Цветовое пространство: RGB
        """
        # Пример: инвертирование цветов
        inverted = 1.0 - image
        
        # Пример: конвертация в PIL для обработки
        batch_size = image.shape[0]
        results = []
        
        for i in range(batch_size):
            # Конвертация: tensor → numpy → PIL
            img_np = (image[i].cpu().numpy() * 255).astype(np.uint8)
            pil_img = Image.fromarray(img_np)
            
            # Обработка через PIL
            pil_img = pil_img.rotate(90)
            
            # Конвертация обратно: PIL → numpy → tensor
            img_np = np.array(pil_img).astype(np.float32) / 255.0
            img_tensor = torch.from_numpy(img_np)
            
            results.append(img_tensor)
        
        result = torch.stack(results)
        return (result,)
```

### Работа с Латентами

```python
class LatentProcessorNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "latent": ("LATENT",),
                "scale": ("FLOAT", {"default": 1.0}),
            }
        }
    
    RETURN_TYPES = ("LATENT",)
    FUNCTION = "process"
    
    def process(self, latent, scale):
        """
        latent: dict с ключом "samples"
                latent["samples"]: torch.Tensor [B, C, H, W]
                Обычно C=4 для SD, H и W = высота/ширина / 8
        """
        # Копируем словарь, чтобы не модифицировать оригинал
        result = latent.copy()
        
        # Масштабируем латенты
        result["samples"] = latent["samples"] * scale
        
        return (result,)
```

### Работа с Моделями

```python
import comfy.model_management as mm
import comfy.utils

class ModelProcessorNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "model": ("MODEL",),
                "strength": ("FLOAT", {"default": 1.0}),
            }
        }
    
    RETURN_TYPES = ("MODEL",)
    FUNCTION = "process"
    
    def process(self, model, strength):
        """
        model: ModelPatcher объект из comfy.model_patcher
        """
        # Клонируем модель для модификации
        cloned_model = model.clone()
        
        # Пример: добавление хука к модели
        def my_hook(module, input, output):
            return output * strength
        
        # Применение патча к модели
        # (это упрощённый пример, реальная модификация сложнее)
        cloned_model.set_model_patch_replace(
            # ... параметры патча
        )
        
        return (cloned_model,)
```

### Создание Узла с Combobox

```python
import folder_paths

class ModelSelectorNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "model_name": (folder_paths.get_filename_list("checkpoints"),),
                "mode": (["fast", "quality", "balanced"],),
            }
        }
    
    RETURN_TYPES = ("MODEL", "CLIP", "VAE")
    FUNCTION = "load_model"
    CATEGORY = "loaders"
    
    def load_model(self, model_name, mode):
        import comfy.sd
        
        # Получаем полный путь к модели
        ckpt_path = folder_paths.get_full_path("checkpoints", model_name)
        
        # Загружаем модель
        out = comfy.sd.load_checkpoint_guess_config(
            ckpt_path,
            output_vae=True,
            output_clip=True,
            embedding_directory=folder_paths.get_folder_paths("embeddings")
        )
        
        return out[:3]  # (model, clip, vae)
```

### Узел с Прогресс-Баром

```python
import comfy.utils

class LongProcessNode:
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "iterations": ("INT", {"default": 100}),
            }
        }
    
    RETURN_TYPES = ("STRING",)
    FUNCTION = "process"
    
    def process(self, iterations):
        # Создаём прогресс-бар
        pbar = comfy.utils.ProgressBar(iterations)
        
        results = []
        for i in range(iterations):
            # Какая-то длительная операция
            result = self.do_something(i)
            results.append(result)
            
            # Обновляем прогресс
            pbar.update(1)
        
        return (f"Processed {iterations} items",)
    
    def do_something(self, i):
        import time
        time.sleep(0.01)
        return i * 2
```

---

## Расширение ComfyUI

### Добавление Custom API Routes

```python
# В вашем custom node файле

from aiohttp import web
from server import PromptServer

@PromptServer.instance.routes.get("/my_extension/status")
async def get_status(request):
    """Кастомный API endpoint"""
    return web.json_response({
        "status": "ok",
        "version": "1.0.0"
    })

@PromptServer.instance.routes.post("/my_extension/process")
async def process_data(request):
    """POST endpoint с обработкой данных"""
    data = await request.json()
    
    # Ваша логика обработки
    result = {
        "processed": True,
        "input": data
    }
    
    return web.json_response(result)
```

### Добавление Frontend Extension

```javascript
// custom_nodes/my_nodes/web/js/my_extension.js

import { app } from "../../scripts/app.js";

// Регистрация расширения
app.registerExtension({
    name: "MyExtension",
    
    async setup() {
        // Вызывается при инициализации
        console.log("My extension loaded!");
    },
    
    async beforeRegisterNodeDef(nodeType, nodeData, app) {
        // Вызывается перед регистрацией каждого типа узла
        if (nodeData.name === "MyCustomNode") {
            // Модификация узла
            const onNodeCreated = nodeType.prototype.onNodeCreated;
            nodeType.prototype.onNodeCreated = function() {
                const r = onNodeCreated?.apply(this, arguments);
                
                // Добавление пользовательских виджетов
                this.addWidget("button", "Click Me", null, () => {
                    alert("Button clicked!");
                });
                
                return r;
            };
        }
    },
    
    async nodeCreated(node) {
        // Вызывается при создании каждого узла
        if (node.comfyClass === "MyCustomNode") {
            // Дополнительная настройка узла
            node.color = "#FF6B6B";
            node.bgcolor = "#4ECDC4";
        }
    },
    
    async loadedGraphNode(node, app) {
        // Вызывается при загрузке узла из workflow
        if (node.type === "MyCustomNode") {
            // Восстановление состояния
        }
    }
});
```

### Добавление Кастомных Виджетов

```javascript
// Создание кастомного виджета
function createColorPickerWidget(node, inputName, inputData, app) {
    const widget = {
        type: "color_picker",
        name: inputName,
        value: inputData[1]?.default || "#FFFFFF",
        
        draw(ctx, node, width, y) {
            // Рисование виджета
            ctx.fillStyle = this.value;
            ctx.fillRect(15, y, width - 30, 20);
        },
        
        mouse(event, pos, node) {
            // Обработка кликов мыши
            if (event.type === "pointerdown") {
                // Открыть color picker
                const input = document.createElement("input");
                input.type = "color";
                input.value = this.value;
                input.onchange = () => {
                    this.value = input.value;
                    app.graph.setDirtyCanvas(true);
                };
                input.click();
            }
        }
    };
    
    node.addCustomWidget(widget);
    return widget;
}
```

### Интеграция с WebSocket Events

```python
# Python сторона - отправка событий

from server import PromptServer

class RealtimeProcessNode:
    def process(self, data):
        server = PromptServer.instance
        
        # Отправка события всем подключённым клиентам
        server.send_sync("my_extension_event", {
            "type": "progress",
            "value": 50,
            "message": "Processing..."
        })
        
        # Обработка...
        
        server.send_sync("my_extension_event", {
            "type": "complete",
            "result": "Done!"
        })
        
        return (data,)
```

```javascript
// JavaScript сторона - получение событий

import { api } from "../../scripts/api.js";

api.addEventListener("my_extension_event", (event) => {
    const data = event.detail;
    
    if (data.type === "progress") {
        console.log(`Progress: ${data.value}% - ${data.message}`);
        // Обновить UI
    } else if (data.type === "complete") {
        console.log(`Complete: ${data.result}`);
    }
});
```

### Добавление Конфигурационных Настроек

```python
# custom_nodes/my_nodes/__init__.py

import os
import json

# Загрузка конфигурации
config_path = os.path.join(os.path.dirname(__file__), "config.json")

DEFAULT_CONFIG = {
    "enable_feature_x": True,
    "api_timeout": 30,
    "cache_size": 100
}

def load_config():
    if os.path.exists(config_path):
        with open(config_path, 'r') as f:
            user_config = json.load(f)
            return {**DEFAULT_CONFIG, **user_config}
    return DEFAULT_CONFIG.copy()

def save_config(config):
    with open(config_path, 'w') as f:
        json.dump(config, f, indent=2)

CONFIG = load_config()

# Использование в узлах
class ConfigurableNode:
    def process(self, data):
        if CONFIG["enable_feature_x"]:
            # Использовать feature X
            pass
        return (data,)
```

### Создание Менеджера Ресурсов

```python
# custom_nodes/my_nodes/resource_manager.py

import os
import json
import folder_paths

class ResourceManager:
    """Менеджер для управления дополнительными ресурсами"""
    
    def __init__(self):
        self.resource_dir = os.path.join(
            folder_paths.get_user_directory(),
            "my_nodes_resources"
        )
        os.makedirs(self.resource_dir, exist_ok=True)
    
    def get_resource_path(self, resource_name):
        """Получить путь к ресурсу"""
        return os.path.join(self.resource_dir, resource_name)
    
    def list_resources(self, category=None):
        """Список доступных ресурсов"""
        resources = []
        for item in os.listdir(self.resource_dir):
            path = os.path.join(self.resource_dir, item)
            if os.path.isfile(path):
                resources.append(item)
        return sorted(resources)
    
    def download_resource(self, url, filename):
        """Загрузить ресурс из интернета"""
        import requests
        
        target_path = self.get_resource_path(filename)
        
        response = requests.get(url, stream=True)
        response.raise_for_status()
        
        with open(target_path, 'wb') as f:
            for chunk in response.iter_content(chunk_size=8192):
                f.write(chunk)
        
        return target_path

# Глобальный экземпляр
resource_manager = ResourceManager()
```

---

## Примеры и Лучшие Практики

### Пример 1: Узел Пакетной Обработки

```python
class BatchImageProcessor:
    """Обрабатывает батч изображений с прогрессом"""
    
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "images": ("IMAGE",),
                "operation": (["blur", "sharpen", "edge_detect"],),
                "strength": ("FLOAT", {
                    "default": 1.0,
                    "min": 0.0,
                    "max": 2.0,
                    "step": 0.1
                }),
            }
        }
    
    RETURN_TYPES = ("IMAGE",)
    FUNCTION = "process_batch"
    CATEGORY = "image/batch"
    
    def process_batch(self, images, operation, strength):
        import comfy.utils
        from PIL import Image, ImageFilter
        import torch
        import numpy as np
        
        batch_size = images.shape[0]
        pbar = comfy.utils.ProgressBar(batch_size)
        
        results = []
        
        for i in range(batch_size):
            # Конвертация для обработки
            img_np = (images[i].cpu().numpy() * 255).astype(np.uint8)
            pil_img = Image.fromarray(img_np)
            
            # Применение операции
            if operation == "blur":
                pil_img = pil_img.filter(ImageFilter.GaussianBlur(radius=strength * 5))
            elif operation == "sharpen":
                pil_img = pil_img.filter(ImageFilter.SHARPEN)
            elif operation == "edge_detect":
                pil_img = pil_img.filter(ImageFilter.FIND_EDGES)
            
            # Конвертация обратно
            img_np = np.array(pil_img).astype(np.float32) / 255.0
            img_tensor = torch.from_numpy(img_np)
            results.append(img_tensor)
            
            pbar.update(1)
        
        result_batch = torch.stack(results)
        return (result_batch,)

NODE_CLASS_MAPPINGS = {
    "BatchImageProcessor": BatchImageProcessor
}
```

### Пример 2: Узел с Кэшированием

```python
import hashlib
import pickle
import os

class CachedProcessorNode:
    """Узел с кэшированием дорогих вычислений"""
    
    cache_dir = None
    
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "data": ("STRING",),
                "use_cache": ("BOOLEAN", {"default": True}),
            }
        }
    
    RETURN_TYPES = ("STRING",)
    FUNCTION = "process"
    
    def __init__(self):
        if CachedProcessorNode.cache_dir is None:
            import folder_paths
            CachedProcessorNode.cache_dir = os.path.join(
                folder_paths.get_user_directory(),
                "cached_processor_cache"
            )
            os.makedirs(CachedProcessorNode.cache_dir, exist_ok=True)
    
    def get_cache_key(self, data):
        """Генерация ключа кэша"""
        return hashlib.md5(data.encode()).hexdigest()
    
    def get_cache_path(self, cache_key):
        """Путь к файлу кэша"""
        return os.path.join(self.cache_dir, f"{cache_key}.pkl")
    
    def expensive_operation(self, data):
        """Дорогая операция"""
        import time
        time.sleep(2)  # Симуляция долгой обработки
        return data.upper()
    
    def process(self, data, use_cache):
        cache_key = self.get_cache_key(data)
        cache_path = self.get_cache_path(cache_key)
        
        # Попытка загрузить из кэша
        if use_cache and os.path.exists(cache_path):
            print(f"Loading from cache: {cache_key}")
            with open(cache_path, 'rb') as f:
                result = pickle.load(f)
            return (result,)
        
        # Выполнение операции
        print(f"Computing result for: {cache_key}")
        result = self.expensive_operation(data)
        
        # Сохранение в кэш
        if use_cache:
            with open(cache_path, 'wb') as f:
                pickle.dump(result, f)
        
        return (result,)

NODE_CLASS_MAPPINGS = {
    "CachedProcessor": CachedProcessorNode
}
```

### Пример 3: Динамический Узел

```python
class DynamicInputNode:
    """Узел с динамическим количеством входов"""
    
    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "input_count": ("INT", {
                    "default": 2,
                    "min": 2,
                    "max": 10
                }),
            }
        }
    
    RETURN_TYPES = ("IMAGE",)
    FUNCTION = "combine"
    CATEGORY = "image"
    
    def combine(self, input_count, **kwargs):
        """
        kwargs будет содержать динамические входы:
        input_0, input_1, input_2, ...
        """
        import torch
        
        # Собираем все входные изображения
        images = []
        for i in range(input_count):
            key = f"input_{i}"
            if key in kwargs:
                images.append(kwargs[key])
        
        if not images:
            raise ValueError("No images provided")
        
        # Комбинирование (например, усреднение)
        combined = torch.mean(torch.stack(images), dim=0)
        
        return (combined,)
    
    @classmethod
    def VALIDATE_INPUTS(cls, input_count, **kwargs):
        """Динамическая валидация"""
        for i in range(input_count):
            if f"input_{i}" not in kwargs:
                return f"Missing input_{i}"
        return True

# Для поддержки динамических входов нужна дополнительная логика
# в frontend части, это продвинутая техника
```

### Лучшие Практики

#### 1. Управление Памятью

```python
class MemoryEfficientNode:
    """Узел с эффективным использованием памяти"""
    
    def process(self, large_data):
        import torch
        import comfy.model_management as mm
        
        # Получаем device с учётом доступной памяти
        device = mm.get_torch_device()
        
        # Обработка по частям для экономии памяти
        chunk_size = 10
        results = []
        
        for i in range(0, len(large_data), chunk_size):
            chunk = large_data[i:i+chunk_size].to(device)
            
            # Обработка
            processed = self.process_chunk(chunk)
            
            # Перемещаем обратно в CPU для освобождения GPU памяти
            results.append(processed.cpu())
            
            # Очистка
            del chunk, processed
            torch.cuda.empty_cache() if torch.cuda.is_available() else None
        
        return (torch.cat(results),)
```

#### 2. Обработка Ошибок

```python
class RobustNode:
    """Узел с надёжной обработкой ошибок"""
    
    def process(self, data):
        try:
            result = self.risky_operation(data)
            return (result,)
        except ValueError as e:
            # Специфичная ошибка
            raise ValueError(f"Invalid input data: {e}")
        except Exception as e:
            # Общая ошибка
            import traceback
            error_msg = f"Error in RobustNode: {e}\n{traceback.format_exc()}"
            raise RuntimeError(error_msg)
    
    def risky_operation(self, data):
        if data is None:
            raise ValueError("Data cannot be None")
        # ... обработка
        return data
```

#### 3. Логирование

```python
import logging

class LoggingNode:
    """Узел с правильным логированием"""
    
    def __init__(self):
        self.logger = logging.getLogger(self.__class__.__name__)
    
    def process(self, data):
        self.logger.info(f"Processing data with shape: {data.shape}")
        
        try:
            result = self.do_processing(data)
            self.logger.debug(f"Processing successful")
            return (result,)
        except Exception as e:
            self.logger.error(f"Processing failed: {e}", exc_info=True)
            raise
```

#### 4. Типизация и Документация

```python
from typing import Tuple, Dict, Any
import torch

class WellDocumentedNode:
    """
    Хорошо документированный узел.
    
    Этот узел делает X, Y и Z.
    
    Inputs:
        image: Входное изображение в формате [B, H, W, C]
        factor: Коэффициент масштабирования (0.1 - 10.0)
    
    Outputs:
        image: Обработанное изображение
        metadata: Словарь с метаданными обработки
    
    Examples:
        >>> node = WellDocumentedNode()
        >>> result = node.process(image, factor=2.0)
    """
    
    @classmethod
    def INPUT_TYPES(cls) -> Dict[str, Dict[str, Tuple]]:
        return {
            "required": {
                "image": ("IMAGE",),
                "factor": ("FLOAT", {
                    "default": 1.0,
                    "min": 0.1,
                    "max": 10.0,
                    "step": 0.1,
                    "tooltip": "Коэффициент масштабирования эффекта"
                }),
            }
        }
    
    RETURN_TYPES = ("IMAGE", "STRING")
    RETURN_NAMES = ("processed_image", "metadata")
    FUNCTION = "process"
    CATEGORY = "examples"
    
    DESCRIPTION = "Подробное описание того, что делает узел"
    
    def process(self, image: torch.Tensor, factor: float) -> Tuple[torch.Tensor, str]:
        """
        Обрабатывает изображение с заданным коэффициентом.
        
        Args:
            image: Тензор изображения
            factor: Коэффициент обработки
            
        Returns:
            Кортеж из (обработанное_изображение, метаданные)
        """
        processed = image * factor
        metadata = f"Processed with factor {factor}"
        
        return (processed, metadata)
```

#### 5. Тестирование

```python
# tests/test_my_node.py

import torch
import sys
import os

# Добавляем путь к custom nodes
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '../custom_nodes/my_nodes'))

from nodes import MyNode

def test_my_node_basic():
    """Базовый тест узла"""
    node = MyNode()
    
    # Создаём тестовые данные
    test_image = torch.rand(1, 512, 512, 3)
    
    # Выполняем узел
    result = node.process(test_image, strength=1.0)
    
    # Проверяем результат
    assert len(result) == 1, "Should return tuple with one element"
    assert result[0].shape == test_image.shape, "Output shape should match input"

def test_my_node_edge_cases():
    """Тест граничных случаев"""
    node = MyNode()
    
    # Тест с нулевой силой
    test_image = torch.ones(1, 64, 64, 3)
    result = node.process(test_image, strength=0.0)
    assert torch.all(result[0] == 0), "Should be zero with strength=0"
    
    # Тест с максимальной силой
    result = node.process(test_image, strength=10.0)
    assert torch.all(result[0] == 10.0), "Should be 10 with strength=10"

if __name__ == "__main__":
    test_my_node_basic()
    test_my_node_edge_cases()
    print("All tests passed!")
```

---

## Заключение

ComfyUI представляет собой мощную и гибкую платформу для создания AI-пайплайнов. Её модульная архитектура позволяет легко расширять функциональность через пользовательские узлы.

### Ключевые Моменты

1. **Понимание Архитектуры**: ComfyUI состоит из нескольких ключевых компонентов - сервера, системы выполнения, узлов и управления моделями.

2. **Два Подхода к Разработке**: 
   - V1 API (классический) - простой и прямолинейный
   - V3 API (современный) - более структурированный и типизированный

3. **Форматы Данных**: Понимание форматов данных (IMAGE, LATENT, MODEL и т.д.) критически важно для разработки узлов.

4. **Оптимизация**: Используйте кэширование, ленивую оценку и эффективное управление памятью.

5. **Расширяемость**: ComfyUI можно расширять не только узлами, но и API endpoints, frontend extensions и пользовательскими виджетами.

### Полезные Ресурсы

- **Официальный репозиторий**: https://github.com/comfyanonymous/ComfyUI
- **Примеры workflows**: https://comfyanonymous.github.io/ComfyUI_examples/
- **Custom nodes примеры**: `/custom_nodes/example_node.py.example`
- **Документация API**: `/comfy_api/`

### Следующие Шаги

1. Изучите существующие узлы в `nodes.py` и `comfy_extras/`
2. Экспериментируйте с простыми custom nodes
3. Изучите продвинутые техники (hooks, model patching, custom samplers)
4. Поделитесь своими узлами с сообществом!

---

**Удачи в разработке для ComfyUI! 🚀**
