import customtkinter as ctk
from gui.main_window import MainWindow
from utils.config import Config

class DreamScapeApp:
    def __init__(self):
        self.config = Config()
        self.setup_theme()
        self.root = ctk.CTk()
        self.main_window = MainWindow(self.root)
        
    def setup_theme(self):
        ctk.set_appearance_mode("dark")
        ctk.set_default_color_theme("blue")
        
    def run(self):
        self.root.title("DreamScape - AI-Powered Interactive Storytelling")
        self.root.geometry("1200x800")
        self.root.mainloop()

if __name__ == "__main__":
    app = DreamScapeApp()
    app.run()
    import json
import os

class Config:
    def __init__(self):
        self.config_file = "config.json"
        self.default_config = {
            "openai_api_key": "",
            "theme": "dark",
            "font_size": 14,
            "max_history_length": 1000,
            "genre": "fantasy"
        }
        self.load_config()
        
    def load_config(self):
        if os.path.exists(self.config_file):
            with open(self.config_file, 'r') as f:
                self.config = {**self.default_config, **json.load(f)}
        else:
            self.config = self.default_config
            self.save_config()
            
    def save_config(self):
        with open(self.config_file, 'w') as f:
            json.dump(self.config, f, indent=2)
            
    def get(self, key):
        return self.config.get(key, self.default_config.get(key))
    
    def set(self, key, value):
        self.config[key] = value
        self.save_config()
        import openai
import json
from utils.config import Config

class AIClient:
    def __init__(self):
        self.config = Config()
        self.setup_openai()
        self.conversation_history = []
        
    def setup_openai(self):
        api_key = self.config.get("openai_api_key")
        if api_key:
            openai.api_key = api_key
        else:
            print("Warning: OpenAI API key not set")
            
    def generate_story_segment(self, prompt, context=None, choices=None):
        """Generate the next story segment based on user input and context"""
        
        system_prompt = self._build_system_prompt(context)
        user_prompt = self._build_user_prompt(prompt, choices)
        
        try:
            response = openai.ChatCompletion.create(
                model="gpt-3.5-turbo",
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": user_prompt}
                ],
                max_tokens=500,
                temperature=0.8
            )
            
            story_segment = response.choices[0].message.content
            self._update_history(prompt, story_segment)
            return story_segment
            
        except Exception as e:
            return f"I apologize, but I encountered an error: {str(e)}\n\nPlease check your API key and try again."
    
    def _build_system_prompt(self, context):
        genre = self.config.get("genre")
        base_prompt = f"""
        You are a creative storytelling AI for DreamScape. Write engaging, descriptive narrative in the {genre} genre.
        
        Guidelines:
        - Write 2-3 paragraphs maximum
        - End with a natural stopping point that presents 2-3 clear choices
        - Maintain consistent characters and world-building
        - Show, don't tell - use vivid descriptions
        - Create meaningful choices that affect the story direction
        """
        
        if context:
            base_prompt += f"\n\nCurrent Story Context:\n{context}"
            
        return base_prompt
    
    def _build_user_prompt(self, prompt, choices):
        if choices:
            return f"Previous choices: {choices}. Current action: {prompt}"
        return prompt
    
    def _update_history(self, user_input, ai_response):
        self.conversation_history.append({"user": user_input, "ai": ai_response})
        # Keep only recent history
        if len(self.conversation_history) > self.config.get("max_history_length"):
            self.conversation_history.pop(0)
            import json
import os
from datetime import datetime
from .ai_client import AIClient

class StoryEngine:
    def __init__(self):
        self.ai_client = AIClient()
        self.current_story = {
            "title": "Untitled Story",
            "started": datetime.now().isoformat(),
            "segments": [],
            "characters": {},
            "locations": {}
        }
        
    def start_new_story(self, genre="fantasy", premise=None):
        """Start a new interactive story"""
        
        start_prompt = premise or "Begin an engaging fantasy story with a mysterious opening"
        
        opening = self.ai_client.generate_story_segment(start_prompt)
        
        self.current_story = {
            "title": "New Adventure",
            "started": datetime.now().isoformat(),
            "genre": genre,
            "segments": [{
                "timestamp": datetime.now().isoformat(),
                "user_input": start_prompt,
                "story_segment": opening,
                "choices_presented": self._extract_choices(opening)
            }],
            "characters": self._extract_characters(opening),
            "locations": self._extract_locations(opening)
        }
        
        return opening
    
    def continue_story(self, user_choice):
        """Continue the story based on user choice"""
        
        context = self._build_context()
        new_segment = self.ai_client.generate_story_segment(
            user_choice, 
            context=context,
            choices=self.current_story["segments"][-1]["choices_presented"] if self.current_story["segments"] else None
        )
        
        # Update story state
        self.current_story["segments"].append({
            "timestamp": datetime.now().isoformat(),
            "user_input": user_choice,
            "story_segment": new_segment,
            "choices_presented": self._extract_choices(new_segment)
        })
        
        # Update characters and locations
        self._update_story_elements(new_segment)
        
        return new_segment
    
    def _build_context(self):
        """Build context from recent story segments"""
        recent_segments = self.current_story["segments"][-3:]  # Last 3 segments
        context = "\n\n".join([seg["story_segment"] for seg in recent_segments])
        return context
    
    def _extract_choices(self, text):
        """Extract potential choices from story text (basic implementation)"""
        # This is a simplified version - you'd want more sophisticated NLP here
        sentences = text.split('.')
        last_sentences = sentences[-3:]  # Look at last few sentences
        choices = []
        
        for sentence in last_sentences:
            if any(keyword in sentence.lower() for keyword in ['choose', 'decision', 'option', 'path', 'whether']):
                choices.append(sentence.strip())
                
        return choices if choices else ["Continue the story", "Explore further", "Make a different choice"]
    
    def _extract_characters(self, text):
        """Basic character extraction - would use spaCy in full implementation"""
        return {"protagonist": "The main character"}
    
    def _extract_locations(self, text):
        """Basic location extraction"""
        return {"starting_point": "Unknown location"}
    
    def _update_story_elements(self, new_segment):
        """Update characters and locations based on new content"""
        # Placeholder for more sophisticated entity recognition
        pass
    
    def save_story(self, filename=None):
        """Save current story to file"""
        if not filename:
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            filename = f"story_{timestamp}.json"
            
        with open(f"data/{filename}", 'w') as f:
            json.dump(self.current_story, f, indent=2)
            
    def load_story(self, filename):
        """Load story from file"""
        with open(f"data/{filename}", 'r') as f:
            self.current_story = json.load(f)
import customtkinter as ctk
from ..core.story_engine import StoryEngine
from .components import StoryDisplay, ChoiceButtons, InputPanel

class MainWindow:
    def __init__(self, root):
        self.root = root
        self.story_engine = StoryEngine()
        self.setup_ui()
        
    def setup_ui(self):
        # Configure grid layout
        self.root.grid_columnconfigure(0, weight=1)
        self.root.grid_rowconfigure(0, weight=1)
        
        # Create main frame
        self.main_frame = ctk.CTkFrame(self.root)
        self.main_frame.grid(row=0, column=0, sticky="nsew", padx=10, pady=10)
        self.main_frame.grid_columnconfigure(0, weight=1)
        self.main_frame.grid_rowconfigure(0, weight=3)  # Story display
        self.main_frame.grid_rowconfigure(1, weight=1)  # Choice buttons
        self.main_frame.grid_rowconfigure(2, weight=0)  # Input panel
        
        # Create components
        self.story_display = StoryDisplay(self.main_frame)
        self.choice_buttons = ChoiceButtons(self.main_frame, self.on_choice_selected)
        self.input_panel = InputPanel(self.main_frame, self.on_text_input)
        
        # Layout components
        self.story_display.grid(row=0, column=0, sticky="nsew", padx=10, pady=(10, 5))
        self.choice_buttons.grid(row=1, column=0, sticky="nsew", padx=10, pady=5)
        self.input_panel.grid(row=2, column=0, sticky="ew", padx=10, pady=(5, 10))
        
        # Start new story
        self.start_new_story()
        
    def start_new_story(self):
        opening = self.story_engine.start_new_story()
        self.story_display.add_segment("Storyteller", opening)
        self.choice_buttons.update_choices(self.story_engine.current_story["segments"][-1]["choices_presented"])
        
    def on_choice_selected(self, choice):
        self.story_display.add_segment("You", choice)
        new_segment = self.story_engine.continue_story(choice)
        self.story_display.add_segment("Storyteller", new_segment)
        self.choice_buttons.update_choices(self.story_engine.current_story["segments"][-1]["choices_presented"])
        
    def on_text_input(self, text):
        if text.strip():
            self.on_choice_selected(text)            
import customtkinter as ctk
from tkinter import scrolledtext

class StoryDisplay(ctk.CTkFrame):
    def __init__(self, parent):
        super().__init__(parent)
        self.setup_ui()
        
    def setup_ui(self):
        self.grid_columnconfigure(0, weight=1)
        self.grid_rowconfigure(0, weight=1)
        
        self.text_area = scrolledtext.ScrolledText(
            self,
            wrap=ctk.WORD,
            font=("Arial", 12),
            bg="#2b2b2b",
            fg="white",
            insertbackground="white"
        )
        self.text_area.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        self.text_area.config(state="disabled")
        
    def add_segment(self, speaker, text):
        self.text_area.config(state="normal")
        self.text_area.insert("end", f"\n\n{speaker}:\n{text}\n")
        self.text_area.see("end")
        self.text_area.config(state="disabled")

class ChoiceButtons(ctk.CTkFrame):
    def __init__(self, parent, choice_callback):
        super().__init__(parent)
        self.choice_callback = choice_callback
        self.buttons = []
        
    def update_choices(self, choices):
        # Clear existing buttons
        for button in self.buttons:
            button.destroy()
        self.buttons.clear()
        
        # Create new buttons
        for i, choice in enumerate(choices[:3]):  # Show max 3 choices
            button = ctk.CTkButton(
                self,
                text=choice,
                command=lambda c=choice: self.choice_callback(c),
                height=40
            )
            button.grid(row=i, column=0, sticky="ew", padx=10, pady=5)
            self.buttons.append(button)

class InputPanel(ctk.CTkFrame):
    def __init__(self, parent, input_callback):
        super().__init__(parent)
        self.input_callback = input_callback
        self.setup_ui()
        
    def setup_ui(self):
        self.grid_columnconfigure(0, weight=1)
        self.grid_columnconfigure(1, weight=0)
        
        self.entry = ctk.CTkEntry(
            self,
            placeholder_text="Type your action or choice here...",
            height=40
        )
        self.entry.grid(row=0, column=0, sticky="ew", padx=(10, 5), pady=10)
        self.entry.bind("<Return>", self.on_enter)
        
        self.send_button = ctk.CTkButton(
            self,
            text="Send",
            command=self.send_input,
            height=40,
            width=80
        )
        self.send_button.grid(row=0, column=1, sticky="ew", padx=(5, 10), pady=10)
        
    def on_enter(self, event):
        self.send_input()
        
    def send_input(self):
        text = self.entry.get()
        if text.strip():
            self.input_callback(text)
            self.entry.delete(0, "end")
import spacy
import subprocess
import sys

def setup_dreamscape():
    print("Setting up DreamScape...")
    
    # Download spaCy model
    try:
        print("Downloading spaCy model...")
        subprocess.check_call([sys.executable, "-m", "spacy", "download", "en_core_web_sm"])
    except Exception as e:
        print(f"Warning: Could not download spaCy model: {e}")
    
    print("Setup complete!")
    print("\nNext steps:")
    print("1. Get an OpenAI API key from https://platform.openai.com/api-keys")
    print("2. Add your API key to config.json")
    print("3. Run: python main.py")

if __name__ == "__main__":
    setup_dreamscape()
                           
