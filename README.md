# Abul
yttsx3  # Voice setup engine = pyttsx3.init()  def speak(text):     engine.say(text)     engine.runAndWait()  def listen():     r = sr.Recogncommand}")             return command.lower()         except:             return ""  # Main Logic command = listen() if "hello" in command:     speak("Hello! Main aapka assistant hoon. Kaise madad karu?")
