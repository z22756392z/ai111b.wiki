[[習題 4 -- 請呼叫 openai api 寫一個程式或系統 · Issue #6 · ccccourse/ai111b (github.com)](https://github.com/ccccourse/ai111b/issues/6)](https://github.com/ccccourse/ai111b/issues/6)

```python
import sys
from PyQt5.QtWidgets import QApplication, QMainWindow, QLabel, QLineEdit, QVBoxLayout, QWidget, QPushButton, QSlider
from PyQt5.QtCore import Qt, QThread, pyqtSignal
import openai

# Set up your OpenAI API credentials
openai.api_key = "OPEN_API_KEY"


class TranslationWorker(QThread):
    translation_complete = pyqtSignal(str)

    def __init__(self, source_text, source_language, target_language):
        super().__init__()
        self.source_text = source_text
        self.source_language = source_language
        self.target_language = target_language

    def run(self):
        response = openai.Completion.create(
            engine="text-davinci-003",
            prompt="translate '" + self.source_text + "' to " + self.target_language,
            max_tokens=1024,
            n=1,
            stop=None,
            temperature=0.5,
        )

        translated_text = response["choices"][0]["text"].strip()
        self.translation_complete.emit(translated_text)


class TranslationApp(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Translation App")
        self.setGeometry(100, 100, 400, 200)

        # Create the UI elements
        self.source_label = QLabel("English")
        self.target_label = QLabel("Chinese")
        self.source_textbox = QLineEdit()
        self.target_textbox = QLineEdit()
        self.target_textbox.setReadOnly(True)
        self.translation_button = QPushButton("Translate")
        self.translation_slider = QSlider(Qt.Horizontal)
        self.translation_slider.setMinimum(0)
        self.translation_slider.setMaximum(1)
        self.translation_slider.setValue(0)
        self.translation_slider.setTickInterval(1)
        self.translation_slider.setTickPosition(QSlider.TicksBelow)

        # Set up the layout
        layout = QVBoxLayout()
        layout.addWidget(self.source_label)
        layout.addWidget(self.source_textbox)
        layout.addWidget(self.target_label)
        layout.addWidget(self.target_textbox)
        layout.addWidget(self.translation_button)
        layout.addWidget(self.translation_slider)

        # Create the main widget and set the layout
        main_widget = QWidget()
        main_widget.setLayout(layout)
        self.setCentralWidget(main_widget)

        # Connect the button to the translation function
        self.translation_button.clicked.connect(self.translate_text)

        self.worker = None

        # Connect the slider value change to update the label
        self.translation_slider.valueChanged.connect(self.update_label)

        # Update the label initially based on the slider value
        self.update_label(self.translation_slider.value())

    def translate_text(self):
        source_text = self.source_textbox.text()

        # Determine the translation direction based on the slider value
        if self.translation_slider.value() == 0:
            source_language = "en"
            target_language = "zh"
        else:
            source_language = "zh"
            target_language = "en"

        if self.worker is not None and self.worker.isRunning():
            # Translation is already in progress, ignore the new request
            return

        self.target_textbox.clear()

        self.worker = TranslationWorker(source_text, source_language, target_language)
        self.worker.translation_complete.connect(self.display_translation)
        self.worker.start()

    def display_translation(self, translated_text):
        self.target_textbox.setText(translated_text)

    def update_label(self, value):
        if value == 0:
            self.source_label.setText("English")
            self.target_label.setText("Chinese")
        else:
            self.source_label.setText("Chinese")
            self.target_label.setText("English")


if __name__ == "__main__":
    # Create the Qt application
    app = QApplication(sys.argv)

    # Create the main window
    window = TranslationApp()
    window.show()

    # Run the event loop
    sys.exit(app.exec_())

```