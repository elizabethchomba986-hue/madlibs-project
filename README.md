# madlibs-project
import streamlit as st

st.title("🎉 Mad Libs Game 🎉")
st.write("Fill in the words below and see your silly story!")

adjective = st.text_input("Enter an adjective:")
animal = st.text_input("Enter an animal:")
place = st.text_input("Enter a place:")
verb = st.text_input("Enter a verb (in -ing form):")
item = st.text_input("Enter an object:")
reaction = st.text_input("Enter a reaction (like laugh or shout):")

if st.button("Generate Story"):
    if all([adjective, animal, place, verb, item, reaction]):
        story = f"Today, I saw a {adjective} {animal} at the {place}. " \
                f"It was {verb} on a {item}, and everyone started to {reaction}!"
        st.success(story)
    else:
        st.warning("Please fill in all the words to generate your story.")
